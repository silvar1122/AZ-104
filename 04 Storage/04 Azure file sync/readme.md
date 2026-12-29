# Azure File Sync: Storage Sync Service Lab

A hands-on lab where I extended an **Azure file share** to a **Windows Server** using **Azure File Sync**. I created a Storage Sync Service, built a sync group, registered a server, and watched files synchronise in both directions, with cloud tiering keeping the local disk lean.

> **Why this project:** many organisations still run on-premises file servers but want cloud durability, backup and central management without a disruptive migration. Azure File Sync is Microsoft's hybrid answer, and I wanted to understand how its components fit together and where the limits and gotchas are.

## Skills demonstrated

| Area | What I practised |
|---|---|
| Hybrid cloud | Connecting an on-premises style Windows Server to Azure storage |
| Azure Storage | Azure Files shares, storage accounts, sync topology |
| Windows Server administration | Installing the sync agent, registering a server, volumes and NTFS paths |
| Architecture | Sync groups, cloud and server endpoints, cloud tiering policies |
| Troubleshooting | Reading sync health, understanding change detection and sync direction |
| Documentation | A repeatable runbook with concepts, limits and lessons learned |

## Architecture

```mermaid
flowchart LR
    subgraph Azure
        SSS[Storage Sync Service]
        SG[Sync group]
        CE[(Cloud endpoint<br/>Azure file share)]
        SSS --> SG
        SG --> CE
    end
    subgraph On-premises / VM
        S1[Registered Windows Server 1<br/>server endpoint: F:\Data]
        S2[Registered Windows Server 2<br/>server endpoint: F:\Shared]
    end
    SG <-->|sync| S1
    SG <-->|sync| S2
```

## Core concepts and limits

| Component | What it is | Limits and rules |
|---|---|---|
| **Storage Sync Service** | The Azure resource responsible for managing synchronisation. It is the top-level container for everything else | Up to **100 sync groups** per service in a single Azure region, and up to **99 registered Windows servers** |
| **Sync group** | Defines a set of locations that are kept identical | Exactly **one cloud endpoint** and up to **50 server endpoints** |
| **Cloud endpoint** | The Azure file share that is the sync group's cloud copy | One per sync group |
| **Registered server** | A Windows Server with the Azure File Sync agent installed and trusted by the Storage Sync Service | A server registers with one Storage Sync Service at a time |
| **Server endpoint** | A specific folder on a registered server that participates in a sync group | Must be an **NTFS path** on the registered server and must **not be on the system volume** |
| **Cloud tiering** | Optional feature that keeps hot files locally and replaces cold files with pointers recalled on demand | Configured per server endpoint, using free-space and date policies |

> The limits above are the ones I worked with in the lab. Microsoft revises scale targets over time, so check the current Azure File Sync documentation before designing a production deployment.

## What I built

| Step | Task | What I learned |
|---|---|---|
| 1 | Created a resource group, a storage account and an **Azure file share** | The share becomes the cloud endpoint, so it must exist first |
| 2 | Created the **Storage Sync Service** | It is the management resource; it holds sync groups and registered servers |
| 3 | Created a **sync group** and added the share as its **cloud endpoint** | A sync group has one cloud endpoint and many server endpoints |
| 4 | Deployed a **Windows Server VM** and attached a separate **data disk** | The server endpoint cannot live on the system volume, so I needed a second volume (such as `F:`) |
| 5 | Installed the **Azure File Sync agent** and **registered the server** with the Storage Sync Service | Registration establishes trust; the server appears under *Registered servers* |
| 6 | Created a **server endpoint** on an NTFS folder on the data volume | The path must be an NTFS path outside the system volume |
| 7 | Enabled **cloud tiering** with a volume free-space policy | Cold files become pointers locally and are recalled when opened |
| 8 | Tested **two-way sync**: created files on the server, then in the Azure share | Server changes sync quickly; changes made directly in the share are picked up by a change-detection job |
| 9 | Checked **sync health** in the portal and cleaned up | Health, errors and file counts are visible per endpoint |

### Example commands

```bash
# Create the sync service and a sync group
az extension add --name storagesync

az storagesync create -g $RG -n sss-lab -l $LOC

az storagesync sync-group create -g $RG --storage-sync-service sss-lab -n sg-lab

# Add the Azure file share as the cloud endpoint
az storagesync sync-group cloud-endpoint create -g $RG --storage-sync-service sss-lab --sync-group-name sg-lab -n ce-lab --storage-account $SA_ID --azure-file-share-name lab-share
```

```powershell
# On the Windows Server: after installing the agent, register the server
Register-AzStorageSyncServer -ResourceGroupName $RG -StorageSyncServiceName sss-lab

# Trigger detection of changes made directly in the Azure file share
Invoke-AzStorageSyncChangeDetection -ResourceGroupName $RG -StorageSyncServiceName sss-lab -SyncGroupName sg-lab -CloudEndpointName ce-lab
```

## Key findings and lessons

1. **The Storage Sync Service is the control point.** It manages synchronisation for everything underneath it: up to 100 sync groups and up to 99 registered servers in one Azure region.
2. **The topology is strict.** A sync group has exactly one cloud endpoint and up to 50 server endpoints, so one share can be mirrored to many servers, but a server folder cannot belong to two sync groups.
3. **A server endpoint is a folder, not a server.** It is an NTFS path on a registered server, and it must not be on the system volume. Adding a dedicated data disk avoids this limitation. (On Azure VMs, also avoid the temporary `D:` drive.)
4. **Registration is separate from endpoint creation.** A server must first be registered with the service (trust), and only then can folders on it become server endpoints.
5. **Sync is bidirectional.** Changes flow from servers to the cloud and from the cloud to other servers. Changes made directly in the Azure share are discovered by a scheduled change-detection job, so they can appear with a delay unless detection is triggered manually.
6. **Cloud tiering saves local disk, not cloud cost.** Cold files remain whole in Azure and become lightweight pointers on the server, then recall automatically when opened. Policies are set per server endpoint.
7. **Azure File Sync is not a backup.** A deletion syncs everywhere. Pair it with share snapshots and Azure Backup for recovery.
8. **Plan folders and volumes up front.** Because of the system-volume rule and endpoint limits, the layout of volumes matters before deployment.

## Troubleshooting notes

| Symptom | Likely cause | Fix |
|---|---|---|
| Cannot create the server endpoint on `C:` | Server endpoints cannot be on the system volume | Add a data disk and use that volume |
| Server not listed in *Registered servers* | Registration not completed, or the agent cannot reach Azure | Re-run registration; check outbound HTTPS connectivity |
| File created in the Azure share does not appear on the server | Change detection has not run yet | Wait, or run `Invoke-AzStorageSyncChangeDetection` |
| Sync errors on specific files | Unsupported characters, locked files or path length | Check the error details on the server endpoint |
| Local disk still full with tiering on | Free-space policy not reached, or files recently accessed | Review the tiering policy; allow time for tiering to run |

## Cleanup

```bash
# Remove server endpoints and the registration first, then everything else
az group delete -n $RG --yes --no-wait
```

Deleting a sync group requires its endpoints to be removed first, and a registered server must be unregistered from the Storage Sync Service before the service is deleted. Leftover registrations can cause delete operations to fail.

## What I would explore next

- Adding a **second server endpoint** to see multi-site synchronisation
- Combining sync with **Azure Backup for file shares** and **share snapshots**
- Securing the setup with **private endpoints** and identity-based access
- Monitoring sync health with **Azure Monitor alerts**
- Comparing File Sync to **Azure Storage Mover** and **Robocopy** for one-off migrations

## Related labs

- Azure Storage Access Management Lab
- Azure Storage Encryption Lab
- Azure Files Lab

## About me

**Your Name**: Cloud / Security Engineer in training
[LinkedIn](https://www.linkedin.com/in/your-profile) | [GitHub](https://github.com/your-username) | your.email@example.com
