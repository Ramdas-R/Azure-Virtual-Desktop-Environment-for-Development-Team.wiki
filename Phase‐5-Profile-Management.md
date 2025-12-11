# Phase 5 — Profile Management (ProfileUnity on Azure Files, delivered via Intune)
 Phase 5 is about configuration and activation: publishing your ProfileUnity configuration, pointing the pre‑installed client to that config, enforcing policies via Microsoft Entra groups, and wiring the profile storage on Azure Files.

## 1) Create a ProfileUnity configuration share on Azure Files
You already have pooled-profiles and personal-profiles for user data. Create a third share for ProfileUnity configuration (e.g., profileunity-config) in the same Premium FileStorage account.

## Share‑level RBAC (Azure Portal → Storage account → File share → Access control (IAM)):

* Storage File Data SMB Share Elevated Contributor → AAD-AVD-Storage-Admins (so admins can set ACLs). [learn.microsoft.com]
* Storage File Data SMB Share Contributor → AAD-AVD-Pooled-Users and AAD-AVD-Personal-Users (read/execute of config files at logon). [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable)

* NTFS ACLs (root of \\stp-avd-profiles-01.file.core.windows.net\profileunity-config), recommended by Liquidware:

* Administrators → Full Control (this folder, subfolders, files)
* Authenticated Users → Modify (this folder only)
* CREATOR OWNER → Modify (subfolders and files only)
* These mirror Liquidware’s guidance for configuration & portability paths. [docs.liquidware.com]

* Why Azure Files with identity‑based access: Azure Files supports Kerberos and identity‑based authorization (RBAC + NTFS) so you avoid storage keys and keep Zero‑Trust alignment. [docs.azure.cn]
## 2) Build and publish your ProfileUnity Configuration (Console)
### From the ProfileUnity Management Console:


* Create configuration → use Guided Configuration Wizard to select a template and set profile portability, folder redirection (as needed), and cloud storage paths. [docs.liquidware.com]


### Set storage paths:

* User profiles (ProfileDisk/portability):

* Pooled: \\stp-avd-profiles-01.file.core.windows.net\pooled-profiles\%username%
* Personal: \\stp-avd-profiles-01.file.core.windows.net\personal-profiles\%username%
* (Your Phase 3 shares already have correct RBAC/ACLs.) [docs.liquidware.com]


* Configuration files path: \\stp-avd-profiles-01.file.core.windows.net\profileunity-config\configurations
 (Liquidware supports “cloud storage”/non‑NETLOGON deployment; specify an alternative UNC path for Client INI and logon scripts.) [docs.liquidware.com]



* Assign filters based on Microsoft Entra security groups (for pooled vs personal policy targets).
* Liquidware documents Entra‑based filters and assignments in the user guide. [docs.liquidware.com]


## Publish/export the configuration to the config share (profileunity-config).
(You can also deploy updated client tools to that path from the Administration → ProfileUnity Tools page.) [docs.liquidware.com]



* What the wizard does: It scaffolds policies for profile portability/redirected folders and can set cloud storage credentials when applicable; you’ll supply your UNC paths for Azure Files. [docs.liquidware.com]

## 3) Bootstrap the pre‑installed client to your config (via Intune, not reinstall)
Because the client is already baked into the image, Phase 5 only needs a lightweight configuration deployment so each session host knows where to fetch the INI/config at logon.
## Option A (recommended for Entra‑joined AVD): Intune Win32 “Configuration Script”


## Package a small PowerShell script that sets:
* User INI path → \\stp-avd-profiles-01.file.core.windows.net\profileunity-config\configurations
* (If applicable) License server connection string
* Any other ProfileUnity bootstrap entries Liquidware suggests for cloud storage scenarios.
* Liquidware provides an Intune Win32 packaging guide for ProfileUnity client/config scripts; adapt it to skip client install (already present) and just deploy the configuration script. [support.li...idware.com]



* Upload the IntuneWin package(s) to Intune Admin Center → Apps → Windows and assign to your AVD device groups (or host pools via dynamic groups). [support.li...idware.com]



* This avoids legacy NETLOGON/GPO bootstrapping, which assumes AD DS computer credentials. Liquidware’s “Not Using NETLOGON?” appendix explicitly allows alternative UNC or cloud storage paths—Intune delivery is a clean fit for Entra‑joined hosts. [docs.liquidware.com]

* Option B (if you still have AD DS/GPO path in hybrid): use the startup script method pointing to the alternative UNC path (your config share), as documented by Liquidware. [docs.liquidware.com]

## 4) Ensure AVD hosts can read the config & mount profile shares


* Cloud Kerberos Ticket Retrieval must be enabled on the hosts (you set the reg key in the image; also deploy via Intune CSP for consistency).

* Intune setting: Kerberos/CloudKerberosTicketRetrievalEnabled (Settings Catalog)
* Reg key:
* BATreg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters /v CloudKerberosTicketRetrievalEnabled /t REG_DWORD /d 1 /fShow more lines


* Microsoft documents this requirement for Entra‑joined devices accessing Azure Files via Entra Kerberos.


* Private Endpoint + Private DNS are already in place, so SMB resolves to *.privatelink.file.core.windows.net and stays inside your VNet. [docs.liquidware.com]


* (Optional UX hardening) Use ProfileUnity Registry module to trust UNC paths and prevent the “Open File ‑ Security Warning” when launching from redirected folders. [support.li...idware.com]



## 5) Validate (end‑to‑end)

* Session host is Entra‑joined and auto‑enrolled in Intune (from Phase 4).
* Confirm the Intune config script applied (Device → Managed apps/report). [support.li...idware.com]
* User logs in → ProfileUnity client loads the configuration from \\stp-avd-profiles-01\profileunity-config\configurations and attaches/creates the user’s profile location under the appropriate Azure Files share per your policies.
* Your RBAC + NTFS ACL model enforces the right access boundaries. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/storage/files/storage-files-identity-auth-hybrid-identities-enable), [docs.liquidware.com]


* Why we don’t “install again”

Golden image already contains the ProfileUnity client. Phase 5 focuses on publishing config and bootstrapping the client to that config (INI path, license server, policies)—not on reinstalling. Liquidware’s guidance also explains how to update client tools if the console version changes, but with a baked image you typically just push configuration and validate. [support.li...idware.com]


### What I can do next for you (quickly)


## Provide a ready‑to‑use Intune configuration script (PowerShell) that:

* Writes the ProfileUnity INI path to your config share,
* Sets license server connection string (if applicable),
* Creates a Scheduled Task at user logon to ensure ProfileUnity processes policies even on first sign‑in (pure Intune method; no GPO). [support.li...idware.com], [joeyverlinden.com], [reddit.com]



* Produce a ProfileUnity configuration checklist (Console) that maps pooled vs personal host pools to the correct Azure Files UNC paths and Entra groups, with a default set of portability/folder redirection rules for AVD.