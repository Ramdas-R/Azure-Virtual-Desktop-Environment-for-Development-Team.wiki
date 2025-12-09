# Phase 2: Networking Setup
## Goal of Phase 2
Create a Virtual Network (VNet) for AVD and related services.
***

### Define subnets for:

* AVD Session Hosts
* Private Endpoints
* Management


### Apply Network Security Groups (NSGs) for traffic control.
### Configure Private DNS Zones for private endpoint name resolution.

###  Step 1: Create Virtual Network

* Go to Azure Portal → Virtual Networks → Create.
* Fill in:

* Name: p-vnet
* Region: Same as your AVD deployment (e.g., East US or your preferred region).
* Address space: Example: 10.0.0.0/16


* Click Next: IP Addresses:

* Add subnets:

* AVD-SessionHosts → 10.0.1.0/24
* PrivateEndpoints → 10.0.2.0/24
* Management → 10.0.3.0/24




* Click Review + Create → Create.


### Step 2: Create Network Security Groups (NSGs)

* Go to Azure Portal → Network Security Groups → Create.
* Create NSGs for:

* AVD-SessionHosts-NSG
* PrivateEndpoints-NSG
* Management-NSG


* Configure rules:

* Inbound: Deny all except required AVD traffic (use service tags like WindowsVirtualDesktop).
* Outbound: Allow Azure services and DNS.


* Associate NSGs with respective subnets.
 ### Step 3: Configure Private DNS Zones

* Go to Azure Portal → Private DNS Zones → Create.
* Create zones for:

* privatelink.file.core.windows.net (for Azure Files)
* privatelink.blob.core.windows.net (if using Blob)
* privatelink.vaultcore.azure.net (if using Key Vault)


* Link these zones to your VNet (p-vnet).


###  Networking is now ready for AVD, Storage, and Private Endpoints.