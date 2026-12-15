# Azure Storage Access Management Lab

A hands-on lab, built and tested with the **Azure CLI**, that implements, breaks and hardens every major way of controlling access to Azure Storage. It covers shared keys, SAS tokens, Microsoft Entra ID with RBAC and ABAC, managed identities, Data Lake ACLs, anonymous access, network controls, hardening and audit logging.

> **Why this project:** misconfigured storage is one of the most common causes of cloud data exposure. I wanted to understand not just *how* each access mechanism works, but *where it fails* and how the mechanisms interact, by testing each one against a real storage account.

## Skills demonstrated

| Area | What I practised |
|---|---|
| Cloud security | Least privilege, defence in depth, removing credential-based access, auditing |
| Identity and access | Microsoft Entra ID, Azure RBAC, ABAC conditions, service principals, managed identities |
| Azure Storage | Blob, Data Lake Storage Gen2, Azure Files access models, SAS types, firewalls, private endpoints |
| Tooling | Azure CLI (Bash), `curl` against the REST API, Azure portal, Log Analytics and KQL |
| Troubleshooting | Diagnosing `AuthorizationPermissionMismatch`, `AuthorizationFailure`, `KeyBasedAuthenticationNotPermitted` and similar errors |
| Documentation | Step-by-step runbook with expected results and checkpoint questions |

## How access to a storage account is decided

A request has to pass every layer that applies:

```mermaid
flowchart LR
    A[Client request] --> B{Network layer<br/>firewall / private endpoint}
    B -->|blocked| X[403 AuthorizationFailure]
    B -->|allowed| C{Authentication<br/>Entra ID / SAS / Key / Anonymous}
    C --> D{Authorization<br/>RBAC + ABAC}
    D -->|no matching role| Y[403 AuthorizationPermissionMismatch]
    D -->|allowed| E{Data-level<br/>ACLs on ADLS Gen2}
    E --> F[Data returned]
```

## What the lab covers

| Part | Topic | What I built and tested |
|---|---|---|
| 0 | Setup | Resource group, storage account, containers, test service principal with zero permissions |
| 1 | Shared Key | Used and rotated account keys; saw why a key means unrestricted, unaudited access |
| 2 | Shared Access Signatures | Account SAS, service SAS, SAS with a stored access policy (and revoked it), compared signing methods |
| 3 | Entra ID and RBAC | Proved Owner cannot read blob data; assigned data-plane roles at container scope; tested least privilege with a service principal; created a user delegation SAS |
| 4 | Managed identities | VM with a system-assigned identity obtaining tokens from IMDS and calling storage with no secrets |
| 5 | ABAC | Role assignment with a condition restricting access to one container |
| 6 | Data Lake ACLs | Hierarchical-namespace account; granted access using POSIX ACLs only, with no RBAC role; learned execute-on-parents and mask rules |
| 7 | Anonymous access | Enabled and disabled public access at account and container level; compared `blob` and `container` levels |
| 8 | Azure Files | Compared key, SAS, identity-based SMB access, share-level RBAC and NTFS permissions |
| 9 | Network controls | Default-deny firewall, IP rules, private endpoint design |
| 10 | Hardening | Disabled shared key access and re-tested every mechanism |
| 11 | Monitoring | Diagnostic logs to Log Analytics; KQL queries by authentication type |

## Key findings and lessons

1. **Management roles do not grant data access.** Even subscription Owner got a 403 when listing blobs through Entra ID. Data access needs a data-plane role such as *Storage Blob Data Contributor*.
2. **...but Owner and Contributor can still reach the data through the account key.** While shared key access is enabled, anyone who can call `listKeys` bypasses every RBAC restriction, ABAC condition and ACL. Disabling shared key access closes that back door.
3. **Effective RBAC permissions are the union of all assignments.** Standard RBAC has no deny, so removing access means removing *every* assignment that grants it.
4. **Not all SAS tokens are equal.** Account and service SAS depend on the account key and are hard to revoke. A stored access policy makes a service SAS revocable. A user delegation SAS is signed through Entra ID, is limited by the signer's own permissions, and keeps working after shared keys are disabled.
5. **Revoking a user delegation SAS is indirect.** Removing the signer's role only suspends it, and it works again if the role returns. `revoke-delegation-keys` invalidates them permanently, but for the whole account.
6. **RBAC is evaluated before ACLs.** On Data Lake accounts, a broad role such as Data Contributor makes ACL restrictions irrelevant. Assign ACLs to groups and use default ACLs so new files inherit permissions (limit: 32 entries per file or folder).
7. **Network rules apply before authorization, and only to the data plane.** Error messages differ: `AuthorizationFailure` points to networking, `AuthorizationPermissionMismatch` points to roles.
8. **Public access has two switches** (account and container) and two useful levels (`blob` allows download by exact URL, `container` also allows listing).
9. **Managed identities remove secrets entirely.** The VM authenticated to storage with no password, key or certificate.
10. **You can only manage what you can see.** Logging `AuthenticationType` shows exactly which clients still depend on keys before you turn them off.

## Recommended end state (what I would deploy in production)

- Access through **Entra ID with RBAC**, assigned to groups at the narrowest scope
- **Managed identities** for workloads running in Azure
- **Shared key access disabled** and **anonymous access disabled** at the account level
- External sharing only through **user delegation SAS** with short expiry
- **Private endpoints** with public network access restricted
- **ACLs on groups** for folder-level control in data lakes
- **Diagnostic logging** and **Azure Policy** to detect drift

## Example commands

```bash
# Grant a read-only data role scoped to one container
az role assignment create \
  --assignee-object-id $SP_OID --assignee-principal-type ServicePrincipal \
  --role 'Storage Blob Data Reader' \
  --scope $SA_ID/blobServices/default/containers/lab-data

# User delegation SAS (signed with Entra ID, not the account key)
az storage blob generate-sas --account-name $SA -c lab-data -n hello.txt \
  --permissions r --expiry $END --auth-mode login --as-user --https-only --full-uri

# Close the account-key back door
az storage account update -n $SA -g $RG --allow-shared-key-access false
```

```kusto
// Which authentication methods are clients actually using?
StorageBlobLogs
| where TimeGenerated > ago(2h)
| summarize Requests = count() by AuthenticationType, StatusText
| order by Requests desc
```

## Repository contents

```
.
├── README.md                 # This file
├── lab-guide.md              # Full step-by-step lab with explanations
└── scripts/                  # Commands from each part (optional)
```

## Running it yourself

**Requirements:** an Azure subscription you can safely experiment in (a sandbox is recommended), Azure CLI 2.50 or later (or Azure Cloud Shell), and permission to create role assignments and app registrations.

**Cost:** a few euros at most, mainly from the small VM in Part 4. Deallocate it when finished.

**Cleanup:**

```bash
az group delete -n rg-storage-access-lab --yes --no-wait
az ad sp delete --id $SP_APPID
```

> The lab uses throwaway resources. No real data, keys or secrets are included in this repository.

## What I would explore next

- Customer-managed keys, encryption scopes and encryption in transit (see my *Azure Storage Encryption Lab*)
- Conditional Access and Privileged Identity Management for time-bound Owner access
- Automating the hardening baseline with Bicep or Terraform and Azure Policy
- Alerting on anomalous storage access with Microsoft Defender for Storage
