# Azure Storage Encryption Lab

A hands-on Azure security lab exploring how Azure Storage protects data at rest, in transit and before it reaches the storage service. I explored different encryption models, managed encryption keys using Azure Key Vault, tested key rotation and revocation, and investigated how encryption and access control work together.

The lab also covers encryption scopes, infrastructure encryption, customer-provided keys, client-side encryption, monitoring and governance.

## Skills demonstrated

| Area | What I practised |
|---|---|
| Cloud security | Defence in depth, encryption at rest, encryption in transit, least privilege and cryptographic key management |
| Azure Storage | Server-side encryption (SSE), Microsoft-managed keys (MMK), customer-managed keys (CMK), encryption scopes and infrastructure encryption |
| Azure Key Vault | RSA key creation, key rotation, version management, key revocation, soft delete and purge protection |
| Identity and access | Microsoft Entra ID, Azure RBAC, user-assigned managed identities, resource IDs, principal IDs and role assignments |
| Cryptography | AES-256, RSA, SHA-256, Base64 encoding, envelope encryption, key wrapping and unwrapping |
| Network security | HTTPS enforcement, minimum TLS versions and secure data transmission |
| REST APIs | HTTP methods, request headers, bearer tokens, authentication, response codes and encrypted blob operations |
| Tooling | Azure CLI, Bash, Docker, OpenSSL, curl, Azure portal and Log Analytics |
| Bash scripting | Variables, command substitution, arrays, pipelines, parameter expansion and JSON queries |
| Monitoring and governance | Key Vault audit logs, Azure Monitor, Kusto Query Language (KQL) and Azure Policy |
| Troubleshooting | Investigating encryption key availability, expired access tokens, malformed HTTP requests, incorrect headers and authentication failures |
| Documentation | Step-by-step runbook with practical exercises, verification commands, expected results and checkpoint questions |

## What the lab covers

| Part | Topic | What I built and tested |
|---|---|---|
| 0 | Setup | Created a resource group, storage account, blob container and test data. Configured data-plane access using Azure RBAC |
| 1 | Default server-side encryption | Inspected the default encryption configuration, verified encrypted blob properties and compared account-scoped and service-scoped encryption keys |
| 2 | Customer-managed keys | Created an Azure Key Vault with RBAC and purge protection, generated an RSA key, configured a user-assigned managed identity and assigned cryptographic permissions. Explored key rotation, automatic version updates, revocation and recovery |
| 3 | Encryption scopes | Configured separate Microsoft-managed and customer-managed encryption scopes within the same storage account. Explored container-level defaults, scope override restrictions and encryption isolation |
| 4 | Infrastructure encryption | Compared standard encryption with double encryption and examined the creation-time requirements for infrastructure encryption |
| 5 | Customer-provided keys | Generated an AES-256 key and SHA-256 fingerprint using OpenSSL, obtained an Entra access token and used the Azure Blob REST API to investigate uploads and downloads with and without encryption keys |
| 6 | Encryption in transit | Examined secure transfer requirements, HTTPS enforcement, minimum TLS versions and the risks of transmitting sensitive information over HTTP |
| 7 | Client-side encryption | Studied how applications encrypt data before uploading it to Azure, including content encryption keys, key encryption keys and envelope encryption |
| 8 | Monitoring and governance | Explored Key Vault diagnostic logs, encryption-related KQL queries, TLS monitoring and Azure Policy definitions for enforcing encryption requirements |
| 9 | Cleanup | Reviewed resource deletion, soft-deleted vault retention, purge protection and the secure disposal of locally generated encryption keys |

## Encryption methods compared

| Feature | Microsoft-managed keys (MMK) | Customer-managed keys (CMK) | Customer-provided keys (CPK) | Client-side encryption |
|---|---|---|---|---|
| Key management | Microsoft | Customer | Customer | Customer |
| Key storage | Microsoft-managed infrastructure | Azure Key Vault or Managed HSM | Application or secure key store | Application or secure key store |
| Encryption performed by | Azure Storage | Azure Storage | Azure Storage | Client application |
| Customer controls key rotation | No | Yes | Yes | Yes |
| Application supplies encryption key per request | No | No | Yes, for applicable operations | No |
| Azure Storage receives plaintext | Yes | Yes | Yes | No |
| Application complexity | Low | Low to medium | High | High |
| Typical use case | General-purpose storage | Regulatory compliance and key ownership | Request-level key control | Highly sensitive data requiring encryption before upload |

## Key findings and lessons

1. **Azure Storage encryption is enabled by default.** Azure Storage automatically encrypts data at rest using AES-256. Server-side encryption cannot be disabled, regardless of the redundancy option or storage tier selected.

2. **Encryption and authorisation serve different purposes.** Encryption protects the confidentiality of data, while RBAC, SAS and ACLs determine who can access it. An authorised user normally receives decrypted data automatically.

3. **Key ownership determines the level of control.** Microsoft-managed keys simplify administration, while customer-managed keys provide greater control over key rotation, revocation, auditing and compliance.

4. **Azure Storage uses envelope encryption.** Data is protected using encryption keys, and the customer-managed key protects the account's root encryption key. This allows key rotation without re-encrypting every existing blob.

5. **Azure Key Vault protects encryption keys.** The actual storage data is encrypted and decrypted by Azure Storage. Key Vault performs cryptographic operations involving the customer-managed key, including wrapping and unwrapping.

6. **Managed identities enable passwordless service-to-service authentication.** The storage account uses a managed identity to authenticate to Azure Key Vault without storing passwords, client secrets or certificates.

7. **Resource IDs, principal IDs and client IDs have different purposes.** Resource IDs are used to attach managed identities to Azure resources, principal IDs are used for RBAC assignments, and client IDs can be used to select an identity during authentication.

8. **Least privilege applies to encryption key management.** The Key Vault Crypto Service Encryption User role provides the permissions required to read key metadata, wrap keys and unwrap keys without granting unnecessary key administration permissions.

9. **Soft delete and purge protection are essential for data recovery.** Soft delete allows deleted keys to be recovered, while purge protection prevents permanent deletion before the retention period expires.

10. **Key rotation and key replacement are different operations.** Rotation creates a new version of an existing key, while replacement changes the encryption configuration to use a different key.

11. **Automatic key rotation is not immediate.** When a key version is unpinned, Azure Storage checks for newer versions approximately once every 24 hours. Previous versions should remain enabled until the transition has been verified.

12. **Customer-managed keys introduce an availability dependency.** Disabling a key or removing the managed identity's cryptographic permissions can make encrypted data inaccessible, even when users retain valid storage permissions.

13. **Encryption scopes provide cryptographic isolation.** Different containers and blobs within the same storage account can use different encryption keys. This supports multi-tenant environments and departmental data isolation.

14. **Encryption scope overrides can be restricted.** Setting `--prevent-encryption-scope-override true` ensures that uploaded blobs comply with the container's default encryption scope.

15. **Some encryption settings must be planned before deployment.** Account-level infrastructure encryption must be enabled during storage account creation. A container's default encryption scope must also be selected when the container is created.

16. **Infrastructure encryption provides defence in depth.** Azure applies a second independent encryption layer using a separate encryption key and implementation. Infrastructure-level encryption always uses Microsoft-managed keys.

17. **Customer-provided keys require the application to retain the encryption key.** Azure Storage processes the supplied key in memory and discards it afterwards. Losing the original key can make the encrypted data permanently unrecoverable.

18. **Authentication tokens and encryption keys are independent.** A valid Entra access token establishes the caller's identity, while the customer-provided key enables the cryptographic operation. Both are required when reading a CPK-protected blob through Entra authentication.

19. **Encoding, hashing and encryption are different concepts.** Base64 represents binary data as text, SHA-256 produces a fingerprint, and AES-256 provides reversible encryption using a secret key.

20. **HTTP response headers provide useful security evidence.** The `x-ms-server-encrypted` header confirms server-side encryption, while `x-ms-encryption-key-sha256` helps verify that a customer-provided encryption key was used.

21. **HTTPS protects sensitive information in transit.** Access tokens, SAS tokens and customer-provided encryption keys must be protected during transmission. Secure transfer requirements and minimum TLS versions help enforce secure communication.

22. **Client-side encryption provides additional confidentiality.** The application encrypts data before uploading it, ensuring that Azure Storage receives ciphertext. This introduces additional application and key management responsibilities.

23. **Encryption does not replace monitoring.** Key Vault audit logs, storage diagnostic logs and Azure Policy help identify failed cryptographic operations, insecure configurations, outdated TLS clients and compliance violations.

## Troubleshooting and practical lessons

| Error or issue | Root cause or investigation | Resolution or learning |
|---|---|---|
| `argument --assignee-object-id: expected one argument` | Empty or unset Bash variable | Retrieved the managed identity's principal ID and verified the variable before assigning the role |
| Empty output from an Azure CLI query | Incorrect JSON property path | Corrected the nested query using `encryption.keyVaultProperties` |
| `KeyVaultEncryptionKeyNotFound` | Azure Storage could not locate the required encryption key for unwrapping | Investigated the active key version, enabled state, managed identity permissions and recovery delays |
| Key rotation not immediately reflected | Azure Storage had not yet adopted the latest key version | Compared the active storage key identifier with the latest Key Vault key identifier |
| `Could not resolve proxy: PUT` | Used lowercase `-x` instead of uppercase `-X` | Corrected the curl HTTP method parameter |
| `Malformed input to a URL function` | Missing `-H` before an encryption header | Rebuilt the Bash array with correctly formatted header arguments |
| `401 InvalidAuthenticationInfo` | Expired Microsoft Entra access token | Requested a fresh access token and rebuilt the authentication header array |
| `200 OK` with and without a customer-provided key | The requested blob appeared to lack CPK protection | Investigated the upload headers, encryption key array and response headers |
| `409 Conflict` expected during a CPK test | Required customer-provided key omitted from a read request | Supply the original encryption key, its SHA-256 fingerprint and the encryption algorithm |
| Variables unavailable after restarting Docker | Bash variables existed only in the previous shell session | Re-established the required environment variables and recognised the importance of secure key persistence |

## Recommended end state (what I would deploy in production)

- **Server-side encryption enabled** across all Azure Storage services, with Microsoft-managed keys as the baseline.
- **Customer-managed keys** for sensitive workloads requiring customer-controlled key management, regulatory compliance or independent key revocation.
- **Azure Key Vault or Managed HSM** for centralised cryptographic key management.
- **Soft delete and purge protection enabled** to prevent premature permanent deletion of encryption keys.
- **Managed identities** for service-to-service authentication, avoiding long-lived application credentials.
- **Least-privilege Azure RBAC roles** with separate responsibilities for key administrators, storage administrators and applications.
- **Automated key rotation policies** with monitoring and verification before retiring previous key versions.
- **Encryption scopes** for departmental, application and tenant-level cryptographic isolation.
- **Encryption scope overrides disabled** where mandatory encryption requirements must be enforced.
- **Infrastructure encryption** for workloads requiring an additional independent layer of encryption.
- **HTTPS-only communication** with a minimum TLS version of 1.2 or higher where supported.
- **Private endpoints and restricted public network access** for sensitive storage accounts and Key Vault resources.
- **Client-side encryption** for highly sensitive information that must remain encrypted before reaching Azure Storage.
- **Secure key backup and recovery procedures** to reduce the risk of permanent data loss.
- **Diagnostic logging and Azure Monitor alerts** for failed key operations, key deletion, key disabling, permission changes and unusual access patterns.
- **Azure Policy** to audit and enforce organisational encryption standards across subscriptions.
- **Regular recovery testing** to verify that encrypted data remains accessible following key rotation, revocation and restoration.

## Overall learning outcome

This lab strengthened my understanding of how Azure protects data throughout its lifecycle and how encryption integrates with identity management, access control, networking and governance.

I developed practical experience with Azure Storage encryption, Azure Key Vault, managed identities, cryptographic key management, REST APIs and Bash scripting. I also learned how to investigate authentication failures, distinguish encryption problems from permission issues and interpret HTTP requests and response headers.

One of my most important takeaways was that **encryption is only as reliable as the management, protection and availability of its keys**. Strong encryption must be supported by least-privilege access, secure key rotation, recovery procedures, monitoring and governance.
