# Production‑ready Golden Image for AVD session hosts that aligns with your decisions:

* Profile management: ProfileUnity
* App management: Microsoft Intune
* Profile storage: Azure Files with Microsoft Entra (Azure AD) Kerberos authentication
* AVD: Entra‑joined session hosts, captured to Shared Image Gallery (SIG) and used in Phase 4 deployment

## 1) Prerequisites (validate before you start)


# Azure Files identity & networking

 * Storage account created (Premium FileStorage recommended for VDI).
*  Microsoft Entra Kerberos authentication enabled on Azure Files (only one identity source per storage account).
*  Private Endpoint for file sub‑resource + Private DNS integration.
*  Share‑level RBAC (Contributor/Reader/Elevated Contributor) and NTFS ACLs (CREATOR OWNER, Domain Admins, Domain Users) on the profile shares. 

## AVD resource provider & RBAC

* Register Microsoft.DesktopVirtualization in Cloud Shell:
(Register-AzResourceProvider -ProviderNamespace Microsoft.DesktopVirtualization)
* PowerShellRegister-AzResourceProvider -ProviderNamespace Microsoft.DesktopVirtualizationShow more lines

Ensure Desktop Virtualization Contributor and Virtual Machine Contributor roles at RG/subscription for the account performing deployments. [github.com], [platform.qa.com]

# 2) Create the Base VM (Golden Image build VM)

We’ll use Windows 11 Enterprise multi‑session Marketplace image. These images include FSLogix out‑of‑the‑box; we’ll disable FSLogix to avoid conflicts with ProfileUnity. Do not enable “Login with Microsoft Entra ID” on the image‑build VM (Microsoft recommends the image VM be deployed without that flag). [docs.azure.cn], [[learn.microsoft.com]](https://learn.microsoft.com/en-us/azure/virtual-desktop/set-up-golden-image), [support.loginvsi.com]

## Portal steps

* Portal → Virtual machines → + Create.
* Image: Windows 11 Enterprise multi‑session (with/without Microsoft 365). [learn.microsoft.com]
* Size: e.g., D4s_v5.
* Authentication: Local admin (password). (Keep Entra login unchecked for this build VM.) [support.loginvsi.com]
* Networking: Use your Management subnet (from Phase 2).
* Disks: Premium SSD (64–128 GB OS).
* Create and RDP in.


# 3) Customize the VM (ProfileUnity + Intune readiness + Azure Files access)
## A) Windows & baseline

* Run Windows Update fully; install required runtimes, browsers, base tools.
* Configure local policies/hardening per your baseline.

## B) Enable Azure Files access from Entra‑joined hosts (Cloud Kerberos)

To allow Entra‑joined session hosts to access Azure Files via Entra Kerberos, enable Cloud Kerberos Ticket Retrieval. You can set it now in the image and also enforce via Intune later with CSP. [doit.com]
( :: Enable Cloud Kerberos ticket retrieval on the image
reg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters /v CloudKerberosTicketRetrievalEnabled /t REG_DWORD /d 1 /f )
BAT:: Enable Cloud Kerberos ticket retrieval on the imagereg add HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters /v CloudKerberosTicketRetrievalEnabled /t REG_DWORD /d 1 /fShow more lines
(Later in Phase 6, you’ll also deploy Intune policy Kerberos/CloudKerberosTicketRetrievalEnabled to all session hosts.) [luke.geek.nz]
## C) Install ProfileUnity Agent (for profile management)

Install the ProfileUnity client silently so every session host built from this image has the agent. In production, you’ll point ProfileUnity to your Azure Files shares (from Phase 3) and manage policies by AAD groups. The Entra Kerberos setup & Private Endpoint ensure secure SMB access for profiles. [luke.geek.nz], [[arinco.com.au]](https://arinco.com.au/blog/entra-only-auth-avd-fslogix/)

## Typical silent install (example):
BAT:: Replace with the actual ProfileUnity installer path and switchesmsiexec /i ProfileUnityClient.msi /qnShow more lines
( 
:: Replace with the actual ProfileUnity installer path and switches
msiexec /i ProfileUnityClient.msi /qn
)
## Configure ProfileUnity during Phase 5: you’ll deploy the ProfileUnity configuration that sets profile paths (e.g., \\stp-avd-profiles-01.file.core.windows.net\pooled-profiles\%username% and ...\personal-profiles\%username%) and applies policies based on Entra groups. (Your Phase 3 shares already have correct RBAC and ACLs.) [learn.microsoft.com], [learn.microsoft.com]

### D) Disable FSLogix (to prevent conflict)

Marketplace multi‑session images include FSLogix. Since you’re standardizing on ProfileUnity, set FSLogix Enabled=0 (or uninstall) to avoid competing profile providers. [docs.azure.cn]

BATreg add HKLM\SOFTWARE\FSLogix\Profiles /v Enabled /t REG_DWORD /d 0 /fsc stop frxsvcsc config frxsvc start= disabledShow more lines
(If you ever want to revert to FSLogix, set Enabled=1 and re‑enable services; Microsoft recommends latest FSLogix builds and notes Marketplace images ship with current versions.) [learn.microsoft.com]
## E) Intune readiness

You’ll auto‑enroll hosts into Intune when you add Entra‑joined session hosts from the AVD portal; there’s a checkbox during VM creation. No additional agent is required in the golden image—Intune MDM enrollment happens via Entra join at deploy time. [headsinthecloud.blog]

## F) Azure Files reachability test (optional)
From the image VM, verify name resolution and SMB path (using a test account that has share‑level RBAC):
BATnslookup stp-avd-profiles-01.privatelink.file.core.windows.netnet use * \\stp-avd-profiles-01.file.core.windows.net\pooled-profilesShow more lines
(Private DNS + PE should resolve to a VNet IP; SMB mounts over 445 privately.) [[nmmhelp.ge...nerdio.com]](https://nmmhelp.getnerdio.com/hc/en-us/articles/26125603073933-Start-VM-on-Connect)

## 4) Clean up, Sysprep, and Capture to Shared Image Gallery (SIG)

Remove from any domain (if you joined for testing). [support.loginvsi.com]
## Run sysprep:
BAT%windir%\system32\sysprep\sysprep.exe /oobe /generalize /shutdownShow more lines

* Portal → the VM → Capture →

* Target Shared Image Gallery (create if needed).
* Image definition (Windows, Gen 2 if your VM is Gen 2).
* Image version (e.g., 1.0.0).
* Create. [support.loginvsi.com]




# 5) Use the Golden Image in Phase 4 (AVD deployment)

Now deploy pooled and personal host pools using this SIG image, with Microsoft Entra joined session hosts and auto‑enroll to Intune. Don’t mix join types within a pool. [help.thorntech.com], [headsinthecloud.blog]

* Portal (summary)

* Host pools → + Create → Pooled (Breadth‑first/Depth‑first) and Personal (Automatic/Direct). [thatlazyadmin.com]
* Virtual machines tab → Image: Shared Image Gallery → select your version.
* Join: Microsoft Entra ID → Enable Intune enrollment. [headsinthecloud.blog]
* Workspace & Application groups → create/register → Assignments to Entra users/groups. [help.thorntech.com]

* Cost optimization (optional): Enable Start VM on Connect (assign Desktop Virtualization Power On Contributor to AVD service principal at subscription scope first). [doit.com], [github.com]

# 6) What changes because you chose ProfileUnity + Intune

* Profiles: Managed by ProfileUnity with data on Azure Files; FSLogix is disabled (no double‑attach). Azure Files identity is Entra Kerberos—you enabled Cloud Kerberos ticket retrieval (reg/Intune CSP) to allow SMB auth from Entra‑joined hosts. [doit.com]
* Apps: Delivered by Intune (Win32/MSIX) after hosts are Entra‑joined + auto‑enrolled; keep golden image lean (OS updates, runtime dependencies, ProfileUnity agent only). [headsinthecloud.blog]
* Storage: Premium Azure Files and private access (PE + Private DNS) for performance and security; share‑level RBAC + directory/file NTFS ACLs enforced. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/answers/questions/1118059/avd-assign-user-to-app-group-and-enable-login), [nmmhelp.ge...nerdio.com], [learn.microsoft.com], [learn.microsoft.com]


# 7) Quick build checklist (copy‑paste)

*  Azure Files: Entra Kerberos, Private Endpoint, Private DNS, RBAC & ACLs set on pooled-profiles / personal-profiles. [arinco.com.au], [nmmhelp.ge...nerdio.com], [learn.microsoft.com], [learn.microsoft.com]
*  Create base VM from Win 11 multi‑session (Marketplace). Do not enable Entra login on build VM. [learn.microsoft.com], [support.loginvsi.com]
*  Install ProfileUnity agent silently; don’t bake LOB apps (Intune will deploy). [luke.geek.nz]
*  Disable FSLogix (Enabled=0, services disabled). [docs.azure.cn]
*  Cloud Kerberos ticket retrieval reg key set (and later enforce via Intune CSP). [doit.com]
*  Sysprep /generalize and Capture to SIG (image definition + version). [support.loginvsi.com]
*  Deploy AVD host pools from SIG image; Entra join + auto‑enroll Intune. [help.thorntech.com], [headsinthecloud.blog]
*  Register app groups to workspace; assign Entra groups to Application groups. [help.thorntech.com]
*  (Optional) Start VM on Connect—assign Power On Contributor at subscription; enable in host pool. [doit.com], [[github.com]](https://github.com/ashishsangraMSFT/azure-ashish-main-docs/blob/main/articles/virtual-desktop/fslogix-profile-container-configure-azure-files-active-directory.md)

***

* The ProfileUnity MSI location and any required bootstrap parameters (config share path, service account if used),
* The Azure Files share UNCs (final),
*  The Entra groups for pooled/personal user assignment,