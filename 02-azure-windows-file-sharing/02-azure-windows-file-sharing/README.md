# Azure Windows Server File Sharing Project

**Category:** Cloud Infrastructure  
**Platform:** Microsoft Azure  
**Technologies:** Windows Server, Azure Virtual Machines, Virtual Network, Subnets, SMB, PowerShell, Windows Firewall, NTFS Permissions

---

## 1. Project Overview

This project demonstrates the deployment and configuration of a Windows Server file-sharing environment using Microsoft Azure.

The solution consists of two Windows Server virtual machines deployed within the same Azure Virtual Network but connected to separate subnets.

VM1 acts as the central file server, hosting an SMB shared folder, while VM2 accesses the shared resources over the private network.

The objective was to gain practical experience in Azure networking, Windows Server administration, SMB file sharing, access control and infrastructure troubleshooting.

## 2. Architecture

The solution follows this communication flow:

**VM2 Client → Azure Virtual Network → VM1 File Server → SMB Shared Folder**

### Infrastructure Configuration

| Component | Configuration |
|---|---|
| Resource Group | `file-sharing-rg` |
| Virtual Network | `file-sharing-vnet` |
| Address Space | `10.0.0.0/16` |
| VM1 | `VM1-FileServer` |
| VM1 Private IP | `10.0.1.4` |
| VM1 Subnet | `vm1-subnet` |
| VM2 | `VM2-Client` |
| VM2 Private IP | `10.0.2.4` |
| VM2 Subnet | `vm2-subnet` |
| Shared Folder | `C:\SharedFiles` |
| SMB Share | `SharedFiles` |
| UNC Path | `\\10.0.1.4\SharedFiles` |

### Architecture Diagram

The environment uses two virtual machines connected through separate subnets within one Azure Virtual Network. VM2 communicates with the SMB share hosted on VM1 using private IP addressing.

## 3. Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Azure Virtual Network
- Azure Subnets
- Windows Server
- Windows File Server Role
- Server Message Block (SMB)
- PowerShell
- Windows Defender Firewall
- NTFS Permissions
- Remote Desktop Protocol (RDP)

## 4. Implementation Steps

### Step 1: Create Azure Virtual Network

Created an Azure Virtual Network named `file-sharing-vnet` with the address space:

`10.0.0.0/16`

Configured two separate subnets:

- VM1 subnet: `10.0.1.0/24`
- VM2 subnet: `10.0.2.0/24`

### Step 2: Deploy Windows Server Virtual Machines

Deployed two Windows Server virtual machines in Microsoft Azure.

**VM1 – File Server**
- Name: `VM1-FileServer`
- Private IP: `10.0.1.4`

**VM2 – Client**
- Name: `VM2-Client`
- Private IP: `10.0.2.4`

Connected both virtual machines to the same virtual network using their respective subnets.

### Step 3: Install Windows File Server Role

Connected to VM1 using Remote Desktop Protocol (RDP).

Installed the Windows File Server role using PowerShell:

```powershell
Install-WindowsFeature FS-FileServer -IncludeManagementTools
```

### Step 4: Create Shared Folder

Created a directory named `SharedFiles` on VM1.

```powershell
New-Item -Path "C:\SharedFiles" -ItemType Directory
```

Created a test file named `Welcome.txt` to verify file-sharing functionality.

### Step 5: Configure Windows Firewall

Enabled the relevant Windows File and Printer Sharing firewall rules to support SMB communication.

```powershell
Enable-NetFirewallRule -DisplayGroup "File and Printer Sharing"
```

### Step 6: Configure SMB File Sharing

Created an SMB network share on VM1.

```powershell
New-SmbShare -Name "SharedFiles" -Path "C:\SharedFiles" -ChangeAccess "azureuser"
```

Configured NTFS Modify permissions for the `azureuser` account.

```powershell
icacls "C:\SharedFiles" /grant "azureuser:(OI)(CI)M" /T
```

### Step 7: Test Network Connectivity

From VM2, tested connectivity to VM1 through SMB TCP port 445.

```powershell
Test-NetConnection 10.0.1.4 -Port 445
```

The test returned:

```text
TcpTestSucceeded: True
```

This confirmed that VM2 could establish a network connection to the SMB service on VM1.

### Step 8: Access Shared Folder from VM2

Accessed the shared folder from VM2 using the UNC network path:

```text
\\10.0.1.4\SharedFiles
```

Successfully opened the shared folder and accessed the existing test file.

### Step 9: Test File Creation and Modification

Performed file-sharing validation from VM2:

1. Created a new file named `VM2-Test.txt` inside the shared folder.
2. Modified the existing `Welcome.txt` file.
3. Returned to VM1 to verify that the newly created file and updated file contents were available.

This confirmed successful two-way file access and modification through the SMB share.

## 5. Project Evidence

The following screenshots document the deployment, configuration, administration and testing process.

### Azure Infrastructure

**01. Virtual Network Configuration**

![Virtual Network Overview](screenshots/01-virtual-network-overview.webp)

**02. VM1 File Server Overview**

![VM1 File Server Overview](screenshots/02-vm1-file-server-overview.webp)

**03. VM2 Client Overview**

![VM2 Client Overview](screenshots/03-vm2-client-overview.webp)

**04. VM1 Private IP Verification**

![VM1 Private IP Verification](screenshots/04-vm1-private-ip-verification.webp)

### Windows Server Administration

**05. File Server Role Installation**

![File Server Role Installed](screenshots/05-file-server-role-installed.webp)

**06. Shared Folder and Test File Creation**

![Shared Folder and Test File](screenshots/06-shared-folder-and-test-file.webp)

### SMB and Security Configuration

**07. SMB Share and Permissions**

![SMB Share and Permissions](screenshots/07-smb-share-and-permissions.webp)

### Network Connectivity and Client Access

**08. VM2 SMB Access and Port Connectivity Test**

![VM2 SMB Access and Port Test](screenshots/08-vm2-smb-access-and-port-test.webp)

### File Sharing Validation

**09. Cross-VM File Creation Verification**

![Cross VM File Creation](screenshots/09-cross-vm-file-creation-verified.webp)

**10. Welcome File Edited on VM2**

![Welcome File Edited on VM2](screenshots/10-welcome-file-edited-on-vm2.webp)

**11. File Modification Visible on VM1**

![File Edit Visible on VM1](screenshots/11-file-edit-visible-on-vm1.webp)

### Additional Installation Evidence

**12. File Server Role Installation Progress**

![File Server Role Installation Progress](screenshots/12-file-server-role-installation-progress.webp)

## 6. Testing and Results

The following tests confirmed that the file-sharing environment was functioning successfully.

| Test | Expected Result | Outcome |
|---|---|---|
| SMB Connectivity | TCP port 445 reachable | Successful |
| Shared Folder Access | VM2 opens VM1 share | Successful |
| File Creation | New file appears on VM1 | Successful |
| File Modification | Changes appear on VM1 | Successful |

### Project Results

Successfully deployed a two-VM Windows Server file-sharing environment in Microsoft Azure.

Configured VM1 as an SMB file server and VM2 as a client accessing shared resources through the private Azure network.

Verified that:

- SMB connectivity through TCP port 445 was successful.
- VM2 could access the shared folder hosted on VM1.
- Files created from VM2 appeared on VM1.
- Files modified from VM2 reflected the changes on VM1.

## 7. Skills Demonstrated

**Microsoft Azure**
- Virtual machine deployment and management.
- Resource group configuration.
- Virtual Network creation and management.
- Subnet configuration.

**Networking**
- Private IP addressing.
- Network segmentation and subnetting.
- Private network communication.
- SMB connectivity testing.

**Windows Server Administration**
- Windows Server configuration.
- File Server role installation.
- Shared folder administration.

**PowerShell**
- Windows feature installation.
- SMB share configuration.
- Firewall management.
- Network connectivity testing.

**Security and Access Management**
- Windows Defender Firewall configuration.
- SMB share permissions.
- NTFS permissions.
- Access control.

**Troubleshooting**
- TCP port connectivity verification.
- Cross-VM file access testing.
- File creation and modification validation.

## 8. Security and Cost Considerations

- Used private IP addresses for communication between the virtual machines.
- Configured Windows Firewall rules to support SMB traffic.
- Configured share and NTFS permissions to control access to shared resources.
- RDP access should be restricted to trusted source IP addresses.
- SMB access should be limited to trusted networks and authorised users.
- Avoid exposing SMB port 445 directly to the public internet.
- Deallocated virtual machines when the lab was not in use to manage Azure costs.
- Reviewed associated disks and public IP resources to manage ongoing Azure expenses.
- Redacted sensitive account and subscription information from public screenshots.

## 9. Future Improvements

- Implement Active Directory Domain Services for centralised authentication.
- Integrate the file server with a Windows Server domain.
- Implement centralised user and group-based access control.
- Configure auditing of shared-folder access.
- Implement automated server backups.
- Explore Azure Monitor for infrastructure monitoring.
- Configure more advanced network security controls.

## 10. Author

**Walter Wodya**

Applied Information Technology Student  
ISBAT University — Uganda

**Certification:** Microsoft Azure Fundamentals (AZ-900)

**GitHub:** [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)

**Portfolio:** [Cloud and IT Infrastructure Portfolio](https://github.com/WodyaWalter02-byte/cloud-it-infrastructure-portfolio)

## Author

**Walter Wodya**

Applied Information Technology Student  
ISBAT University — Uganda

GitHub: [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)
