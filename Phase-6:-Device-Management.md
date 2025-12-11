# Phase 6: Device Management (Microsoft Intune) for your AVD environment.
Since your golden image already includes ProfileUnity, Phase 6 focuses on enrollment, policy baselines, security hardening, update management, and app delivery—all Intune‑centric and tuned for Windows Enterprise multi‑session.

## Key context

* Intune management of AVD multi‑session is GA. You can target device‑scope policies to device groups and user‑scope policies to user groups (don’t cross‑assign). Azure portal lets you auto‑enroll Entra‑joined session hosts during host‑pool VM creation. [learn.microsoft.com], [techcommun...rosoft.com]
* Entra‑joined AVD multi‑session VMs generally must be enrolled at creation; enrolling “after the fact” isn’t supported in the Azure portal UI today, whereas Hybrid‑joined hosts can be enrolled via GPO/co‑management. Plan accordingly for future host adds. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/azure-virtual-desktop-multi-session)

## A. Intune Enrollment & Grouping
### 1) Enroll session hosts (at VM creation)
* When you add session hosts (Phase 4), in the Azure Virtual Desktop portal workflow:

* Join type: Microsoft Entra ID joined
* Enroll the VM with Intune: Enable (checkbox)
* This registers the host with Entra ID and auto‑enrolls to Intune. [learn.microsoft.com]

If hosts already exist and are Entra‑joined but not Intune‑enrolled, the approved method is to recreate with the Intune enrollment option. Hybrid‑joined hosts can leverage GPO auto‑enrollment or co‑management. [learn.microsoft.com]

### 2) Create logical groups
* In Intune admin center:

* Device groups (dynamic):

* AVD-SessionHosts-Pooled → rule on host pool tag/name or VM naming convention.
* AVD-SessionHosts-Personal.


### User groups:

* AAD-AVD-Pooled-Users, AAD-AVD-Personal-Users.
* Use device groups for device‑scope policies and user groups for user‑scope policies (supported on multi‑session). [learn.microsoft.com]




## B. Configuration Profiles (Settings Catalog)

Intune’s Settings catalog supports device and user scope configuration on Windows Enterprise multi‑session (GA). Apply device‑scope to device groups; user‑scope to user groups. [learn.microsoft.com]

### 1) Azure Files access (Entra Kerberos)
Create a custom profile to enable Cloud Kerberos Ticket Retrieval (required for Entra‑joined hosts to mount Azure Files via Kerberos):

* Platform: Windows 10 and later → Templates → Custom
* OMA‑URI: ./Device/Vendor/MSFT/Policy/Config/Kerberos/CloudKerberosTicketRetrievalEnabled
* Data type: Integer → Value: 1
* Assign: AVD-SessionHosts-* device groups. [learn.microsoft.com], [tbone.se]

(You already set a registry key in the image; Intune enforces it consistently.) [learn.microsoft.com]
### 2) Core device hardening (samples)
### Create Settings catalog profiles for:

* Endpoint Protection / Defender AV & Firewall (device scope): baseline antivirus, cloud‑delivered protection, Firewall state = On. (Endpoint security policies are supported for multi‑session.) [[techcommun...rosoft.com]](https://techcommunity.microsoft.com/blog/azurevirtualdesktopblog/intune-device-configuration-for-azure-virtual-desktop-multi-session-vms-is-now-g/3294444)
* Desktop experience optimizations (device scope): adopt a curated set aligned to AVD optimization guidance (e.g., turn off customer experience, disable nonessential “fun facts”, Event Viewer web links). [avdpunks.com]
* RDP client restrictions (security posture): combine with AVD host‑pool RDP property defaults (e.g., clipboard/drive redirection disabled by default as of July 2025; enable selectively if needed). [docs.azure.cn]

### 3) User‑scope policies (optional and supported)

* User settings via Settings catalog (scope=user) for AVD multi‑session (GA).
* User PowerShell scripts to run in user context at sign‑in (assign to user groups). [[learn.microsoft.com]](https://learn.microsoft.com/en-us/answers/questions/2141073/enroll-avd-multi-session-to-intune)


## C. Compliance Policies & Conditional Access
### 1) Compliance policies (AVD‑specific cautions)
* Create a Windows (device) compliance policy for session hosts:

* Minimum OS version per your baseline.
* Defender AV / Firewall required.
* BitLocker: avoid requiring on session hosts unless you explicitly encrypt VM OS disks (many AVD hosts skip BitLocker; rely on Azure disk encryption/SSE). Test before enforcing.
* Mark device noncompliant if Defender signatures stale.
* Apply to device groups; surface compliance in Conditional Access for AVD client apps. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/azure-virtual-desktop-multi-session), [learn.microsoft.com]

### 2) Conditional Access (at Entra ID)
Require MFA for AVD access, restrict legacy auth, and use risk‑based controls. Microsoft’s security baseline & CAF guidance recommend MFA, least privilege RBAC, and logging. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/answers/questions/2141073/enroll-avd-multi-session-to-intune), [learn.microsoft.com]

## D. Updates & Servicing

* Windows Update for Business (WUfB) via Intune: create device‑scope profiles for quality/feature updates and active hours tuned to your maintenance window; this is a common approach for AVD multi‑session where Azure Update Manager support has caveats. Validate for your tenant. [learn.microsoft.com], [techcommun...rosoft.com]
* For image updates, continue your golden image process (rebuild/capture into SIG), then reimage/scale‑in hosts; this remains the most deterministic method for large changes. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/azure-virtual-desktop-multi-session)


## E. App Delivery with Intune

* Win32 apps: package with IntuneWinAppUtil, upload to Intune → Apps → Windows app (Win32), configure install/uninstall, requirements, detection, dependencies, and assign to device groups (system context) or user groups (user context, supported). [[learn.microsoft.com]](https://learn.microsoft.com/en-us/intune/intune-service/fundamentals/azure-virtual-desktop-multi-session), [thedeploym...tguy.co.uk], [recastsoftware.com]
* If targeting user groups on multi‑session, ensure app rules are compatible; many admins prefer system context for consistency across pooled hosts. [recastsoftware.com]


* Since ProfileUnity client is already in the image (Phase 5), use Intune for configuration scripts or runtime components (if any) rather than re‑installing the client. Liquidware’s Intune guide shows packaging client/config scripts—adapt to config‑only in your case. [support.li...idware.com]


##  F. Cost & Availability
Enable Start VM on Connect (already covered in Phase 4) and ensure RBAC is set at subscription scope for the Desktop Virtualization Power On Contributor role (service principal 9cdead84-a844-4324-93f2-b2e6bb768d07). This reduces idle compute, complements autoscale, and is supported for pooled/personal pools. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-kerberos), [github.com]

## G. End‑to‑end Portal Steps (quick checklist)

* AVD enrollment at creation

* Add VMs to host pools → Join = Entra ID → Enroll with Intune = On. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-kerberos)


## Intune groups

* Create device groups: AVD-SessionHosts-Pooled, AVD-SessionHosts-Personal.
* Use user groups from Phase 4 assignments. [learn.microsoft.com]


### Profiles (Settings catalog)

Kerberos Cloud ticket retrieval (custom OMA‑URI) → assign to device groups. [learn.microsoft.com]
Endpoint Protection/Firewall baseline → device groups. [[techcommun...rosoft.com]](https://techcommunity.microsoft.com/blog/azurevirtualdesktopblog/intune-device-configuration-for-azure-virtual-desktop-multi-session-vms-is-now-g/3294444)
Desktop optimizations for AVD → device groups. [avdpunks.com]
(Optional) User‑scope settings & scripts → user groups. [learn.microsoft.com]


### Compliance & CA

* Compliance: Defender/Firewall required, OS version checks; test BitLocker policy. [learn.microsoft.com]
* Conditional Access: MFA + least privilege RBAC. [learn.microsoft.com], [learn.microsoft.com]


### Updates

WUfB configuration profile for multi‑session hosts; plan image updates via SIG. [learn.microsoft.com], [learn.microsoft.com]


### Apps (Win32)

Package and assign in system context to device groups where possible. [learn.microsoft.com]


### Cost control

Enable Start VM on Connect; set subscription‑level RBAC for the service principal. [learn.microsoft.com]




## H. Validation & Troubleshooting

* Check enrollment status: Intune → Devices; newly created AVD hosts should show managed after creation with auto‑enroll. Entra‑joined “after‑the‑fact” enrollment is not supported—plan rebuilds if needed. [learn.microsoft.com]
* Azure Files mount: verify Kerberos ticket (e.g., klist) and successful SMB mount to your shares via Private Endpoint/DNS. If tickets don’t refresh, enforce the CSP policy and reboot; see Microsoft’s troubleshooting guidance. [learn.microsoft.com], [learn.microsoft.com]
* Policy targeting: ensure device vs user scope assignments match the supported scopes for multi‑session; assignments to the wrong scope will show Error/Not applicable. [learn.microsoft.com]


### What I can deliver next (fast)


### Ready‑to‑import Intune profiles:

* Cloud Kerberos Ticket Retrieval (OMA‑URI),
* AVD optimization (Settings catalog set),
* Endpoint security (Defender + Firewall). [learn.microsoft.com], [[avdpunks.com]](https://avdpunks.com/2022/02/05/intune-configuration-profiles-for-avd-optimization/), [techcommun...rosoft.com]



* Win32 packaging stubs for any runtime components or monitoring agents (e.g., Defender updates, your observability agent), with detection rules and requirements tailored to multi‑session. [learn.microsoft.com]


* A policy‑to‑group mapping matrix for your pooled vs personal pools (device vs user scope).