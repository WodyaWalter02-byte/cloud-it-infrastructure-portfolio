# Azure Windows File Sharing Using Two Virtual Machines

**Category:** Cloud Infrastructure  
**Platform:** Microsoft Azure  
**Technologies:** Windows Server, Azure Virtual Machines, Azure Virtual Network, SMB, PowerShell, Windows Firewall, RDP

## 1. Project Overview

This project demonstrates the deployment and configuration of a Windows-based network file-sharing solution using two virtual machines hosted in Microsoft Azure.

One virtual machine was configured as a central file server, while the second virtual machine acted as a client accessing shared files over the private network using the Server Message Block (SMB) protocol.

The objective was to gain practical experience in Azure infrastructure deployment, Windows Server administration, network configuration, file-sharing services, access permissions and cross-machine connectivity.

## 2. Architecture

The solution consists of two Windows virtual machines deployed within an Azure Virtual Network.

**Architecture flow:**

VM2 Client → Azure Virtual Network → VM1 File Server → SMB Shared Folder → Shared Files

**Network Configuration:**

| Resource | Configuration |
|---|---|
| Resource Group | file-sharing-rg |
| Virtual Network | file-sharing-vnet |
| Address Space | 10.0.0.0/16 |
| File Server | VM1-FileServer |
| File Server IP | 10.0.1.4 |
| Client | VM2-Client |
| Client IP | 10.0.2.4 |
| Shared Folder | C:\SharedFiles |
| SMB Share | SharedFiles |

**Network Share Path:**

`\\10.0.1.4\SharedFiles`

## 3. Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Windows Server
- Windows File Server Role
- Server Message Block (SMB)
- PowerShell
- Windows Defender Firewall
- Network Security Groups (NSG)
- Remote Desktop Protocol (RDP)

## 4. Implementation Steps

### Step 1: Create Azure Virtual Network

Created an Azure Virtual Network named `file-sharing-vnet` with an address space of `10.0.0.0/16`.

Configured separate subnets for the file server and client virtual machines.

### Step 2: Deploy Azure Virtual Machines

Deployed two Windows virtual machines within the Azure Virtual Network.

- VM1-FileServer: Central file server.
- VM2-Client: Client machine.

### Step 3: Configure Network Connectivity

Verified the private IP addresses assigned to both virtual machines.

- File Server: `10.0.1.4`
- Client: `10.0.2.4`

### Step 4: Connect to Windows Server

Established remote connections to both virtual machines using Remote Desktop Protocol (RDP).

### Step 5: Install Windows File Server Role

Used PowerShell to install the Windows File Server role and management tools.

`Install-WindowsFeature FS-FileServer -IncludeManagementTools`

Verified successful installation.

### Step 6: Create Shared Directory

Created a directory named `C:\SharedFiles` on the file server.

Created a test document named `Welcome.txt` to verify file-sharing functionality.

### Step 7: Configure SMB File Sharing

Created an SMB share named `SharedFiles` pointing to the shared directory.

`New-SmbShare -Name "SharedFiles" -Path "C:\SharedFiles" -ChangeAccess "azureuser"`

Configured the necessary sharing and folder permissions.

### Step 8: Configure and Test Client Access

Accessed the shared directory from VM2 using:

`\\10.0.1.4\SharedFiles`

Verified that the client could access the shared folder and view its contents.

### Step 9: Perform Cross-VM File Sharing Tests

Created and modified test documents from the client virtual machine.

Verified that changes made from VM2 were reflected on the file server.

## 5. Project Evidence

The following screenshots document the actual deployment, configuration and testing process.

### A. Azure Infrastructure

**01. Virtual Network Overview**

![Azure Virtual Network Overview](screenshots/01-virtual-network-overview.webp)

**02. File Server Virtual Machine Overview**

![File Server VM Overview](screenshots/02-vm1-file-server-overview.webp)

**03. Client Virtual Machine Overview**

![Client VM Overview](screenshots/03-vm2-client-overview.webp)

### B. Network Configuration

**04. File Server Private IP Verification**

![Private IP Verification](screenshots/04-vm1-private-ip-verification.webp)

### C. Windows Server Administration

**05. File Server Role Installed**

![File Server Role Installed](screenshots/05-file-server-role-installed.webp)

**12. File Server Role Installation Progress**

![File Server Role Installation Progress](screenshots/12-file-server-role-installation-progress.webp)

### D. Shared Folder Configuration

**06. Shared Folder and Test File Creation**

![Shared Folder and Test File](screenshots/06-shared-folder-and-test-file.webp)

**07. SMB Share and Permissions**

![SMB Share and Permissions](screenshots/07-smb-share-and-permissions.webp)

### E. Client Connectivity and Testing

**08. VM2 SMB Access and Port Test**

![VM2 SMB Access and Port Test](screenshots/08-vm2-smb-access-and-port-test.webp)

**09. Cross-VM File Creation Verified**

![Cross VM File Creation](screenshots/09-cross-vm-file-creation-verified.webp)

### F. File Sharing Verification

**10. Welcome File Edited on VM2**

![Welcome File Edited on VM2](screenshots/10-welcome-file-edited-on-vm2.webp)

**11. File Edit Visible on VM1**

![File Edit Visible on VM1](screenshots/11-file-edit-visible-on-vm1.webp)

## 6. Results

Successfully deployed and configured a Windows file-sharing environment using two Azure virtual machines.

Installed the Windows File Server role, created an SMB shared directory and configured the necessary sharing and folder permissions.

Verified that the client virtual machine could access the shared directory over the Azure private network.

Successfully created and modified files from the client machine and confirmed that the changes were visible on the file server.

## 7. Skills Demonstrated

- Azure virtual machine deployment
- Azure Virtual Network configuration
- Windows Server administration
- PowerShell administration
- Windows File Server role installation
- SMB file-sharing configuration
- File and folder permissions management
- Windows Firewall configuration
- Private IP networking
- Remote server administration using RDP
- Cross-VM connectivity testing
- Network troubleshooting

## 8. Security Considerations

- Configured SMB access for the intended user account.
- Enabled the required Windows Firewall File and Printer Sharing rules.
- Used private IP addressing for communication between virtual machines.
- Configured file and folder access permissions.
- Used RDP for remote server administration.

**Future security improvements:**

- Restrict RDP access to trusted IP addresses.
- Restrict SMB access to authorised network segments.
- Implement least-privilege access permissions.
- Consider Active Directory integration.
- Enable appropriate monitoring and auditing of file access.

## 9. Future Improvements

- Implement Active Directory Domain Services.
- Configure centralised user and group management.
- Implement automated file backups.
- Configure Azure Monitor for infrastructure monitoring.
- Implement more granular NTFS and SMB permissions.
- Explore Azure Files as a managed cloud file-sharing alternative.
- Automate infrastructure deployment using PowerShell or Terraform.

## 10. Author

**Walter Wodya**

Applied IT Student | Aspiring Cloud and Infrastructure Engineer

**GitHub:** [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)

**LinkedIn:** [Add LinkedIn Profile URL]
