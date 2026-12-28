# Azure Windows File Sharing

## Project Overview

This project demonstrates the implementation of a network-based file-sharing solution using Microsoft Azure and Windows Server virtual machines.

Two Windows virtual machines were deployed within an Azure Virtual Network. One VM was configured as a file server, while the second VM acted as a client accessing shared files through the Server Message Block (SMB) protocol.

## Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Windows Server
- Azure Virtual Network
- Network Security Groups
- PowerShell
- SMB File Sharing
- Remote Desktop Protocol (RDP)

## Infrastructure Configuration

| Resource | Configuration |
|---|---|
| Resource Group | file-sharing-rg |
| Virtual Network | file-sharing-vnet |
| Address Space | 10.0.0.0/16 |
| File Server | VM1-FileServer |
| File Server Private IP | 10.0.1.4 |
| Client VM | VM2-Client |
| Client Private IP | 10.0.2.4 |
| Shared Folder | C:\SharedFiles |
| SMB Share | SharedFiles |
| Location | South Africa North |

## Implementation Steps

### 1. Azure Network Configuration
Created an Azure Virtual Network and configured subnets for the two virtual machines.

### 2. Virtual Machine Deployment
Deployed two Windows virtual machines:
- VM1-FileServer: File server.
- VM2-Client: Client machine.

### 3. File Server Configuration
Installed the Windows File Server role using PowerShell.

### 4. Shared Folder Creation
Created the directory `C:\SharedFiles` and added a test document named `Welcome.txt`.

### 5. SMB Configuration
Created an SMB share named `SharedFiles` and configured access permissions.

### 6. Network Connectivity Testing
Verified connectivity between the virtual machines and configured file-sharing access.

### 7. Cross-VM File Sharing Verification
Accessed the shared directory from VM2 using:

`\\10.0.1.4\SharedFiles`

Created and modified files from the client machine and verified that the changes were visible on the file server.

## Project Screenshots

Screenshots documenting the deployment, configuration and testing process are available in the `screenshots` folder.

## Skills Demonstrated

- Azure infrastructure deployment
- Windows Server administration
- Virtual networking
- PowerShell administration
- SMB configuration
- File and folder permissions
- Network troubleshooting
- Cross-machine file sharing

## Outcome

Successfully configured and tested a Windows file-sharing environment using two Azure virtual machines, demonstrating how network users can access and modify shared resources across virtual machines.

