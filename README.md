# Implementing-High-Availability-for-an-Application-18-
Implementing High Availability for an Application  

# Azure Windows Virtual Machine Deployment (ARM Template)

This Azure Resource Manager (ARM) template deploys a Windows Server Virtual Machine configured with **Trusted Launch** (Secure Boot & vTPM), a dedicated Virtual Network, Network Security Group (RDP enabled), Public IP address, and Boot Diagnostics.

> **Architecture Note:** As currently written, this template deploys a **single standalone VM**. If your goal is **High Availability (HA)**, see the [High Availability Considerations](#high-availability-considerations) section below for the additional resources required.

---

## Resources Deployed

| Resource Type | Name / Pattern | Purpose |
| :--- | :--- | :--- |
| `Microsoft.Storage/storageAccounts` | `bootdiags<uniqueString>` | Standard_LRS storage account for VM boot diagnostics |
| `Microsoft.Network/publicIPAddresses` | `myPublicIP` (configurable) | Public IP with DNS label for external access |
| `Microsoft.Network/networkSecurityGroups` | `default-NSG` | Allows inbound TCP traffic on port `3389` (RDP) |
| `Microsoft.Network/virtualNetworks` | `MyVNET` (`10.0.0.0/16`) | Virtual network with subnet `Subnet` (`10.0.0.0/24`) |
| `Microsoft.Network/networkInterfaces` | `myVMNic` | Attaches the VM to the subnet and Public IP |
| `Microsoft.Compute/virtualMachines` | `simple-vm` (configurable) | Windows Server VM (`Standard_D2s_v5` by default) |
| `Microsoft.Compute/virtualMachines/extensions` | `GuestAttestation` | Conditionally installed when `TrustedLaunch` is enabled |

---

## Parameters

| Parameter | Type | Default Value | Description |
| :--- | :--- | :--- | :--- |
| `adminUsername` | `String` | *(Required)* | Administrator username for the VM |
| `adminPassword` | `SecureString` | *(Required, min 12 chars)* | Administrator password for the VM |
| `vmName` | `String` | `simple-vm` | Name of the Virtual Machine |
| `vmSize` | `String` | `Standard_D2s_v5` | Azure VM size |
| `OSVersion` | `String` | `2022-datacenter-azure-edition` | Windows Server image SKU |
| `location` | `String` | `[resourceGroup().location]` | Azure region for all resources |
| `publicIpName` | `String` | `myPublicIP` | Name of the Public IP resource |
| `publicIPAllocationMethod` | `String` | `Dynamic` | `Dynamic` or `Static` |
| `publicIpSku` | `String` | `Basic` | `Basic` or `Standard` |
| `dnsLabelPrefix` | `String` | Auto-generated | Unique DNS prefix for the Public IP |
| `securityType` | `String` | `TrustedLaunch` | `Standard` or `TrustedLaunch` (enables Secure Boot & vTPM) |

---

## Deployment Instructions

### Prerequisites
- An active Azure subscription
- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) installed and authenticated (`az login`)

### Deploy via Azure CLI

1. **Create a Resource Group:**
   ```bash
   az group create --name <resource-group-name> --location <azure-region>
