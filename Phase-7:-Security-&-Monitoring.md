# Phase 7: Security & Monitoring,
with exact portal steps, health checks, and alerting. Everything below assumes your profiles are managed by ProfileUnity and stored on Azure Files with Microsoft Entra Kerberos authentication.

## Phase 7 — Security & Monitoring (ProfileUnity)
## 7.1 Goals & Scope

* End‑to‑end observability of AVD: user connections, agent health, session host performance.
* Storage health for Azure Files profile shares: latency, capacity and throttling.
* ProfileUnity diagnostics: logging locations, quick “diag” bundle, and Userinit integrity.
* Proactive alerting (metrics + KQL) and secure secrets (Key Vault) for ProfileUnity licensing/automation.

* Why these tools: Azure Virtual Desktop Insights (workbooks) and diagnostic settings give you connection/agent telemetry at the control plane, while Azure Files metrics handle SMB performance and capacity. ProfileUnity’s client logs/diag tool provide deep, per‑user troubleshooting. [thedeploym...tguy.co.uk], [ninjaone.com], [learn.microsoft.com]

## 7.2 Create & Attach a Log Analytics Workspace (AVD Insights)

* Create: Azure Portal → Create a resource → Log Analytics workspace → select subscription/RG/region → Create. [[thedeploym...tguy.co.uk]](https://thedeploymentguy.co.uk/how-to-package-and-deploy-win32-apps/)
* Register provider (if not already): Portal → Subscriptions → your subscription → Resource providers → search Microsoft.Insights → Register. [petri.com]
* Agent & DCR (AMA): Use Azure Monitor Agent (AMA) (Log Analytics agent retired Aug 31 2024) and Data Collection Rules for session hosts feeding AVD Insights. [techpress.net]
* Enable AVD Insights prerequisites in the workspace (recommended performance counters & Windows event logs per the configuration workbook). [thedeploym...tguy.co.uk]

## 7.3 Push AVD Diagnostic Settings to Log Analytics
## For each AVD resource (Host pool, Workspace, Application group):

* Open resource → Monitoring → Diagnostic settings → + Add diagnostic setting.
* Logs: select relevant categories (Connections, AgentHealthStatus, HostRegistration, Errors, Checkpoints, Management, Network/Graphics, Autoscale) → Send to Log Analytics (choose your LA workspace). [[ninjaone.com]](https://www.ninjaone.com/blog/how-to-register-azure-devices-into-intune/)
* Save, then verify data starts flowing (first events appear within a few minutes). [ninjaone.com]

* These logs power the Insights workbook and custom queries (e.g., WVDAgentHealthStatus, WVDConnections, RTT/bandwidth network data). [joeyverlinden.com]


## 7.4 Insights Workbook (AVD observability)

* Portal → Azure Virtual Desktop → Insights or Monitor → Workbooks → deploy Azure Virtual Desktop Insights and bind to your LA workspace. [thedeploym...tguy.co.uk], [cloudinfra.net]
* (Optional) Import Microsoft’s public AVD Overview workbook for extended visuals; customize parameters per host pool. [systemcent...rdudes.com]

* You’ll get connection success/failure, agent health, RTT/bandwidth trends, and registration/graphics telemetry from your diagnostic streams. [joeyverlinden.com]

## 7.5 Azure Files (ProfileUnity profile shares) — Metrics & Alerts
### A) Visualize performance
### From your FileStorage account:

* Storage account → Monitoring → Metrics → set Metric namespace = File.
* Chart Success E2E Latency (end‑to‑end), Success Server Latency, Availability, Transactions, File Capacity—filter by FileShare dimension to isolate pooled-profiles and personal-profiles. Use Average aggregation for latency/availability. [[learn.microsoft.com]](https://learn.microsoft.com/en-us/fslogix/overview-faq), [hanessa.tech]

### B) Create actionable alerts (portal)

* Throttling: Signal Transactions + dimension Response type (choose throttled responses) → alert when > 0 (3 of 3 minutes). [headsinthecloud.blog]
* Capacity ≥ 80%: Signal File Capacity + dimension FileShare; threshold at 80% of quota. [headsinthecloud.blog]
* High server latency: Signal Success Server Latency; pick a threshold based on Premium baseline (e.g., > 15–20 ms). [learn.microsoft.com]
* Availability < SLA: Signal Availability (Average) below 99.9%. [headsinthecloud.blog]

* How: Portal → Monitor → Alerts → + Create → Alert rule → select Scope (file service) → Signal/metric → set threshold/aggregation → Action Group → Create. [learn.microsoft.com], [docs.liquidware.com]

## 7.6 ProfileUnity Health — Logging, Diag, Userinit Integrity
### A) Where to find logs (default)

* User logs: %temp%\ProfileUnity (default level Fatal)
* System/service logs: C:\Windows\Temp\ProfileUnity\... (Profile, UIA, Elevation services default to Debug)
* Startup.exe log: C:\Windows\Temp\ProfileUnity (client install issues)
* (You can redirect logs to a share during troubleshooting.) [support.li...idware.com], [linkedin.com]

### B) Flip client logging to DEBUG (console)
* ProfileUnity Console → Configuration Management → Main → Change Client Log Settings → Logging level = Debug (optional: Client Logging Path = \\server\share\%username%\logs) → Update → redeploy configuration. [linkedin.com]
### C) One‑click diagnostics bundle
Run on an affected host (normal user context):
*  C:\Program Files\ProfileUnity\Client.NET\LwL.ProfileUnity.Client.Diagnostic.exe
* It creates LwL_ProfileUnity_Client_Diagnostic_*.zip in %temp% containing client/service logs and environment details; downloadable Diag Tool is also available. [learn.microsoft.com]
### D) Userinit integrity (critical for logon)
 * ProfileUnity inserts its Userinit executable in:
* HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\Userinit →
* C:\Program Files\ProfileUnity\Client.Net\LwL.ProfileUnity.Client.Userinit.exe, C:\Windows\System32\userinit.exe
* The CmdService watches and reverts unexpected changes. If a third‑party installer overwrites this value, update ExpectedUserinit/OriginalUserinit under:
* HKLM\SOFTWARE\Liquidware Labs\ProfileUnity (and WOW6432Node) to include the extra entry so the monitor keeps your intended chain. [joeyverlinden.com]

## 7.7 Enforce Microsoft Entra Kerberos on session hosts (for Azure Files)
* Ensure AVD hosts retrieve a Cloud Kerberos Ticket at logon (needed for SMB access to Azure Files):

* Intune Custom OMA‑URI:

* OMA‑URI: ./Device/Vendor/MSFT/Policy/Config/Kerberos/CloudKerberosTicketRetrievalEnabled
* Data type: Integer; Value: 1


### Or Registry (already set in the image):
* HKLM\SYSTEM\CurrentControlSet\Control\Lsa\Kerberos\Parameters → CloudKerberosTicketRetrievalEnabled=1 (DWORD)
* Policy CSP reference confirms this setting is supported on Windows 11+ and enables cloud Kerberos at logon. [learn.microsoft.com]

## 7.8 Proactive Alerts (AVD & Hosts)
### A) KQL: Connection failure rate (> 5% in last 30 min)
* KQLWVDConnections| where TimeGenerated > ago(30m)| summarize failures = countif(ConnectionStatus == "Failed"),          total = count() by bin(TimeGenerated, 5m), HostPool| extend failureRatePct = round(100.0 * failures / total, 2)| where failureRatePct > 5Show more lines
* Create a log alert on this query (fire when rows > 0). [joeyverlinden.com], [docs.liquidware.com]
### B) KQL: Agent unhealthy hosts (last 15 min)
* KQLWVDAgentHealthStatus| where TimeGenerated > ago(15m)| summarize unhealthy = countif(AgentStatus != "Healthy") by HostName| where unhealthy > 0Show more lines
* Set an Action Group (email/Teams/webhook) to notify ops. [joeyverlinden.com]

* Creating alert rules: Portal → Monitor → Alerts → + Create → Alert rule; choose scope = your LA workspace (for log alerts), paste KQL, schedule evaluation & lookback, attach Action Group. [learn.microsoft.com]


## 7.9 Security Baselines & Governance

* Apply Microsoft’s Azure Virtual Desktop security baseline: segmented VNets, NSGs, least‑privilege RBAC, MFA/Conditional Access, managed identities, central logging; monitor compliance in Defender for Cloud. [learn.microsoft.com]
* Follow Cloud Adoption Framework guidance for identity, networking, and monitoring in AVD landing zones. [github.com]


## 7.10 Optional: Key Vault for ProfileUnity license keys / secrets
* Store ProfileUnity license strings, automation credentials, and other sensitive values in Azure Key Vault (not in config files).
* Recommendations:

* Use RBAC permission model (e.g., Key Vault Secrets User for read) and least‑privilege; prefer RBAC over legacy Access Policies. [docs.azure.cn]
* Enable soft delete + purge protection, private endpoints, and rotation for secrets. [tbone.se], [go2share.net]


## 7.11 One‑Page Runbook (copy/paste)
### AVD Insights

* Create LA workspace; register Microsoft.Insights. [[thedeploym...tguy.co.uk]](https://thedeploymentguy.co.uk/how-to-package-and-deploy-win32-apps/), [petri.com]
* Migrate/enable AMA + DCR; turn on AVD Insights prereqs. [techpress.net], [thedeploym...tguy.co.uk]
* On each AVD resource: Diagnostic settings → Log Analytics (select all key logs). [ninjaone.com]
* Deploy AVD Insights workbook; validate data. [thedeploym...tguy.co.uk]

## Azure Files

* Chart Success E2E/Server Latency, Availability, File Capacity; filter by FileShare. [learn.microsoft.com]
* Create alerts: Throttling, Capacity ≥ 80%, High latency, Availability. [headsinthecloud.blog]

## ProfileUnity

* Set DEBUG logging (console) and redirect logs to \\server\share\%username%\logs during triage. [linkedin.com]
* Run Client Diagnostic tool to collect the zip bundle. [learn.microsoft.com]
* Verify Userinit chain and Expected/OriginalUserinit keys if logon processing breaks after 3rd‑party installs. [joeyverlinden.com]

## Kerberos

* Enforce CloudKerberosTicketRetrievalEnabled = 1 via Intune OMA‑URI (device scope). [learn.microsoft.com]

## Alerts

* Add log alerts for connection failures and agent health; route to Action Groups. [docs.liquidware.com], [learn.microsoft.com]


## 7.12 Validation

* Insights shows connection graphs, agent health, RTT; if empty, verify diagnostic settings and workspace selection. [[thedeploym...tguy.co.uk]](https://thedeploymentguy.co.uk/how-to-package-and-deploy-win32-apps/), [ninjaone.com]
* Azure Files metrics/alerts change state under load; validate thresholds. [learn.microsoft.com]
* ProfileUnity: confirm logs in %temp%\ProfileUnity & C:\Windows\Temp\ProfileUnity; run the Diagnostic to capture all context for a supportable bundle.