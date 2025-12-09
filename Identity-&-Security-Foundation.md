#  Phase 1 (Identity & Security) Adjustments
## Users:
* Create 60 users in Azure AD (50 for pooled, 10 for personal VMs).
##  * Organize them into two groups:
* AVD-Pooled-Users
* AVD-Personal-Users
## Conditional Access:
* Apply MFA for both groups.
## RBAC:
*  Assign roles for managing AVD resources.
 ## Impact on Later Phases
Phase 4 (AVD Deployment):
Create one pooled host pool for 50 users.
Create 10 personal host pools (or personal desktops) for individual users.
## Phase 3 (Storage):
*  Create two file shares in the storage account
*  pooled-profiles for pooled users.
*  personal-profiles for personal VMs.
## ProfileUnity:
* Configure separate policies for pooled vs personal desktops.

## I will now give you exact Azure Portal steps for Phase 1, considering these groups:
## Step-by-Step in Azure Portal
* Create Azure AD Tenant
* Go to Azure Active Directory → Manage tenants → Create.
* Select Azure AD → Name: p-tenant → Domain: p.onmicrosoft.com.
## Add Users
* Go to Azure AD → Users → Bulk create.
* Download CSV template → Add 60 users.
* Upload CSV → Click Submit.
## Create Groups
* Go to Azure AD → Groups → New group.
* Group 1: AVD-Pooled-Users → Add 50 users.
* Group 2: AVD-Personal-Users → Add 10 users.
## Enable MFA
* Go to Azure AD → Security → Conditional Access → New policy.
* Name: Require MFA for AVD.
* Assign both groups → Cloud apps: Azure Virtual Desktop.
* Grant: Require MFA → Enable policy.
## Assign RBAC Roles
* Go to Azure AD → Roles and administrators.
* Assign Virtual Machine Administrator Login to AVD admins.
* Assign User Administrator for user management.

###  Phase 1 is now ready for implementation.