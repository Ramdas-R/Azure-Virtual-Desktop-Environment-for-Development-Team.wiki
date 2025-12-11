# Welcome to the Azure-Virtual-Desktop-Environment-for-Development-Team wiki!

## Project Name: Azure-Virtual-Desktop-Environment
This project implements a secure, cloud-only virtual desktop infrastructure (VDI) using Microsoft Azure. It is designed to provide scalable, secure, and centralized management for enterprise workloads without any on-premises dependency.
## Key Components

* Azure Active Directory (AAD): Centralized identity management with Multi-Factor Authentication (MFA) and Conditional Access for Zero Trust security.
* Azure Virtual Desktop (AVD): Provides virtual desktops for users, including pooled desktops for 50 users and personal desktops for 10 users.
* ProfileUnity: Advanced profile management and personalization for user environments.
* Azure Storage Account: Centralized storage for user profiles and data, secured with Private Endpoints.
* Virtual Network (VNet): Segmented subnets for AVD session hosts, private endpoints, and management, protected by Network Security Groups (NSGs).
* Microsoft Intune: Device compliance and configuration management.
* Optional: Azure Key Vault for secure storage of secrets and automation credentials.


## Architecture Highlights

*  Zero Trust Security: MFA, Conditional Access, NSGs, and Private Endpoints.
*  Centralized Profile Management: ProfileUnity integrated with Azure Files.
*  Scalability: Supports pooled and personal desktops.
*  Monitoring & Governance: Azure Monitor and Log Analytics for performance and security insights.


## Implementation Phases

* Identity & Security Foundation (Azure AD, MFA, Conditional Access)
* Networking Setup (VNet, NSGs, Private DNS Zones)
* Storage Configuration (Azure Files with Private Endpoints)
* Virtual Desktop Deployment (AVD host pools and session hosts)
* Profile Management (ProfileUnity integration)
* Device Management (Intune policies)
* Security & Monitoring (Alerts, Logs, Access Reviews)

<img width="975" height="650" alt="image" src="https://github.com/user-attachments/assets/64f96714-73d9-4675-8877-a2c0fc0b7ddc" />
