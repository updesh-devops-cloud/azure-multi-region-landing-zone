# Azure Multi-Region Landing Zone (India & USA)

[![Terraform](https://img.shields.io/badge/Terraform-%3E%3D1.6.0-7B42BC?style=for-the-badge&logo=terraform)](https://www.terraform.io/)
[![Azure](https://img.shields.io/badge/Microsoft_Azure-Multi--Region-0078D4?style=for-the-badge&logo=microsoftazure)](https://azure.microsoft.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

Modular Terraform Infrastructure-as-Code (IaC) implementing an enterprise **Multi-Region Azure Landing Zone** across **India** and **USA**, fronted by **Azure Front Door** and **WAF-enabled Application Gateways**, with segmented **4-tier VNets** (`Frontend`, `Backend`, `Database`, `Bastion`), **Internal Load Balancers**, **Azure Firewall**, **VPN Gateway**, **Azure Key Vault**, **Storage Account**, and **Azure Policy** governance.

```mermaid
graph TD
    Users[Users] --> FD[Azure Front Door]
    FD --> AppGW_IN[Application Gateway + WAF - India]
    FD --> AppGW_US[Application Gateway + WAF - USA]
    AppGW_IN --> FE_IN[Frontend Subnet + NSG]
    FE_IN --> ILB_IN[Internal Load Balancer]
    ILB_IN --> BE_IN[Backend Subnet + NSG]
    BE_IN --> DB_IN[Database Subnet + NSG]
    AppGW_US --> FE_US[Frontend Subnet + NSG]
    FE_US --> ILB_US[Internal Load Balancer]
    ILB_US --> BE_US[Backend Subnet + NSG]
    BE_US --> DB_US[Database Subnet + NSG]
```