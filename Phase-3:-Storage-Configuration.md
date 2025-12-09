# What we’ll do now (Phase 3)

* 1. Create a Premium Azure Files storage account, 
* 2) Enable Microsoft Entra (Azure AD) authentication for SMB (Kerberos),
* 3) Create two file shares (pooled-profiles and personal-profiles),
* 4) Add a Private Endpoint and Private DNS, and
* 5) Assign share‑level permissions (RBAC).

## 1. These steps align with Microsoft’s guidance for VDI workloads and identity‑based access to Azure Files.

## Prerequisites (quick check)

Identity source decision: Azure Files allows only one identity source per storage account (Microsoft Entra Kerberos, AD DS, or Entra Domain Services). We’ll use Microsoft Entra Kerberos (Azure AD) as you requested. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/storage/files/virtual-desktop-workloads)
RBAC & ACL model: You must grant share‑level access via Azure RBAC and enforce per‑directory/file access using Windows ACLs. (We’ll set share‑level RBAC here; detailed directory ACLs can be applied later when you configure ProfileUnity.) (https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable),
Performance tier: For AVD profiles, Microsoft recommends Premium Azure Files (FileStorage) for low latency and higher IOPS. 

## Step‑by‑Step (Azure Portal)
## 1) Create the Storage Account (Premium for Azure Files)

Azure Portal → Create a resource → Storage account.
Basics

Subscription / Resource group: your AVD RG.
Storage account name: e.g., stp-avd-profiles-01 (globally unique).
Region: same as your VNet.
Performance: Premium.
Account type: FileStorage (Premium Azure Files).
Redundancy: ZRS (if available) or LRS for cost efficiency. (Premium FileStorage supports ZRS in many regions.) [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable)

## Networking

Keep Public network access enabled for now (we’ll lock it down after creating the Private Endpoint). [github.com]

Data protection / Advanced

Ensure Secure transfer required = Enabled.
Leave Storage account key access Enabled (often needed for initial ACL staging from an admin VM).
(https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-assign-share-level-permissions)

Review + create → Create.

Why Premium: Better latency/IOPS for hundreds/thousands of concurrent profile operations; matches Microsoft’s VDI guidance. [learn.microsoft.com]

## 2) Enable Microsoft Entra (Azure AD) Kerberos Authentication for Azure Files

* Go to Storage accounts → select stp-avd-profiles-01.
* Left pane → File shares → Identity-based access (or Active Directory under File shares).
* Click Set it up under Microsoft Entra Kerberos.
* Enable the Microsoft Entra Kerberos checkbox.

(Optional, hybrid identities) If you’ll assign Windows ACLs to synced AD groups/users, you may populate Domain name and Domain GUID as guided by the portal/script to allow directory/file-level permissions management.

Save.

Portal will provision the Entra Kerberos service principal and link it to this storage account for SMB.
Notes
• You can’t enable AD DS and Entra Kerberos on the same storage account—only one identity source. 
• For hybrid users (synced from AD DS), setting Windows ACLs typically requires line‑of‑sight to a domain controller; plan to apply per‑folder ACLs from a domain‑joined admin VM later (Phase 5).

## 3) Create the File Shares
 ## In the same storage account → File shares → + File share.
# Create:

Name: pooled-profiles → Tier: Premium (in FileStorage it’s implied) → Quota: start with e.g., 2–5 TiB (adjust after sizing tests).
Name: personal-profiles → same settings.
Sizing depends on expected users & average profile container size; Premium supports up to 100 TiB/share and large IOPS/throughput. [[docs.azure.cn]](https://docs.azure.cn/en-us/storage/files/storage-files-authorization-overview)

## 4) Assign Share‑Level Permissions (Azure RBAC)

Share‑level permissions grant access to the share; Windows ACLs still govern folders/files inside. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/storage/files/virtual-desktop-workloads)


Open each share (pooled-profiles, personal-profiles) → Access control (IAM) → + Add → Add role assignment.
Assign roles to your Entra groups:

For pooled users (read/write, no privilege escalation): Storage File Data SMB Share Contributor → target group like AAD-AVD-Pooled-Users.
For personal users: Storage File Data SMB Share Contributor → group AAD-AVD-Personal-Users.
For AVD/IT admins who must manage permissions (rare): Storage File Data SMB Share Elevated Contributor. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/storage/files/virtual-desktop-workloads)


(Alternative for cloud‑only scenarios) You can set a default share‑level permission for all authenticated identities (Reader/Contributor/Privileged). Use cautiously; it’s useful when specific AD groups aren’t synced. [learn.microsoft.com]

## 5) Add a Private Endpoint for Azure Files (+ Private DNS)

Private Endpoints keep SMB traffic on your VNet via Private Link and are strongly recommended for production. 
In the storage account → Networking → Private endpoint connections → + Private endpoint.
Basics

Name: pep-stp-avd-files → Region: same as storage account.

Resource

Resource type: Microsoft.Storage/storageAccounts → select your account.
Target sub‑resource: file (you can create separate PEs for blob, queue, etc., but we need file for Azure Files SMB). [thatlazyadmin.com]

## Virtual network

VNet: your AVD VNet → Subnet: PrivateEndpoints (as per your Phase 2).

### DNS

Integrate with private DNS zone: Enabled → The portal will create/attach privatelink.file.core.windows.net and link it to your VNet. (This enables seamless name resolution to the PE IP.)

* Review + create → Create.
(After PE is Approved) Back on Networking → set Public network access = Disabled to force private‑path only. (Do this after verifying connectivity.) [[github.com]](https://github.com/MicrosoftDocs/azure-docs/blob/main/articles/private-link/tutorial-private-endpoint-storage-portal.md)

* NSG tip: Ensure the PrivateEndpoints subnet allows required traffic (PE NIC is injected; don’t block it). Private Endpoint itself doesn’t need inbound rules; just avoid NSG denies that affect the NIC.(https://learn.microsoft.com/en-us/fslogix/how-to-configure-profile-container-azure-files-active-directory)

## 6) Validate Access (from a test VM or AVD session host)

* From a Microsoft Entra joined Windows VM in your AVD VNet, sign in as a user in the RBAC‑granted group and run:
BATnet use * \\stp-avd-profiles-01.file.core.windows.net\pooled-profilesShow more lines
If PE + Private DNS are in place, name resolves to *.privatelink.file.core.windows.net and mounts over port 445 privately. (Note: Some ISPs block 445 over the Internet; Private Endpoint avoids that.) [petervanderwoude.nl]

## What’s configured now

* Premium Azure Files storage for AVD profiles (designed for VDI scale/perf).(https://learn.microsoft.com/en-us/azure/storage/files/virtual-desktop-workloads)
* Microsoft Entra Kerberos identity‑based SMB access (no DC line‑of‑sight needed for cloud‑only users; hybrid supported).
* Two shares: pooled-profiles & personal-profiles with correct share‑level RBAC.
* Private Endpoint + Private DNS so traffic stays inside your VNet; ready to disable public access.

Common gotchas (and how we’ve addressed them)

* Only one identity source per storage account → we used Entra Kerberos. If later you need AD DS, use a separate storage account. [learn.microsoft.com]
Share vs directory/file permissions → RBAC grants share access; Windows ACLs must still be set for folders (we’ll do this when we wire up ProfileUnity policies).(https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable)
Port 445 blocking by ISPs → Private Endpoint + Private DNS ensures private path; avoid public access.