# Azure Windows Server File Sharing

**Category:** Cloud Infrastructure  
**Platform:** Microsoft Azure  
**Technologies:** Windows Server, Azure Virtual Machines, Virtual Network, Subnets, SMB, PowerShell, Windows Firewall, NTFS Permissions

## 1. Project Overview

This project demonstrates the deployment and configuration of a Windows Server file-sharing environment using Microsoft Azure.

The solution consists of two Windows Server virtual machines deployed within the same Azure Virtual Network but connected to separate subnets.

VM1 acts as the central file server, hosting an SMB shared folder, while VM2 accesses the shared resources over the private network.

The objective was to gain practical experience in Azure networking, Windows Server administration, SMB file sharing, access control and infrastructure troubleshooting.

## 2. Architecture

The solution follows this communication flow:

**VM2 Client → Azure Virtual Network → VM1 File Server → SMB Shared Folder**

![Azure Windows Server File Sharing Architecture](architecture.png)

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

Created an Azure Virtual Network named `file-sharing-vnet` with the address space `10.0.0.0/16`.

Configured two separate subnets:

- VM1 subnet: `10.0.1.0/24`
- VM2 subnet: `10.0.2.0/24`

### Step 2: Deploy Windows Server Virtual Machines

Deployed two Windows Server virtual machines in Microsoft Azure.

- VM1-FileServer: `10.0.1.4`
- VM2-Client: `10.0.2.4`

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

`TcpTestSucceeded: True`

### Step 8: Access Shared Folder from VM2

Accessed the shared folder from VM2 using the UNC network path:

```text
\\10.0.1.4\SharedFiles
```

Successfully opened the shared folder and accessed the existing test file.

### Step 9: Test File Creation and Modification

Created a new file named `VM2-Test.txt` from VM2 inside the shared folder.

Modified the existing `Welcome.txt` file from VM2.

Verified from VM1 that the newly created file and updated file contents were available.

## 5. Project Evidence

The following screenshots document the deployment, configuration and testing process.

### Azure Infrastructure

**01. Virtual Network Configuration**

![Virtual Network Configuration](screenshots/01-vnet-overview.png)

**02. VM1 File Server Overview**

![VM1 File Server](screenshots/02-vm1-overview.png)

**03. VM2 Client Overview**

![VM2 Client](screenshots/03-vm2-overview.png)

### Windows Server Administration

**04. Windows File Server Role Installation**

![File Server Role Installation](screenshots/04-file-server-role.png)

**05. Shared Folder Creation**

![Shared Folder Creation](screenshots/05-shared-folder.png)

### SMB and Security Configuration

**06. Windows Firewall Configuration**

![Windows Firewall Configuration](screenshots/06-firewall-configuration.png)

**07. SMB Share Configuration**

![SMB Share Configuration](screenshots/07-smb-share-configuration.png)

**08. NTFS Permissions Configuration**

![NTFS Permissions](screenshots/08-ntfs-permissions.png)

### Network Connectivity Testing

**09. SMB Connectivity Test**

![SMB Connectivity Test](screenshots/09-smb-connectivity-test.png)

**10. Shared Folder Access from VM2**

![VM2 Shared Folder Access](screenshots/10-vm2-shared-folder-access.png)

### File Sharing Validation

**11. Cross-VM File Creation**

![Cross VM File Creation](screenshots/11-cross-vm-file-creation.png)

**12. Cross-VM File Modification**

![Cross VM File Modification](screenshots/12-cross-vm-file-modification.png)

## 6. Results

Successfully deployed a two-VM Windows Server file-sharing environment in Microsoft Azure.

Configured VM1 as an SMB file server and VM2 as a client accessing shared resources through the private Azure network.

Verified that:

- SMB connectivity through TCP port 445 was successful.
- VM2 could access the shared folder hosted on VM1.
- Files created from VM2 appeared on VM1.
- Files modified from VM2 reflected the changes on VM1.

## 7. Skills Demonstrated

- Azure virtual machine deployment.
- Azure Virtual Network configuration.
- Subnetting and private IP addressing.
- Windows Server administration.
- Windows File Server role installation.
- SMB file-sharing configuration.
- PowerShell administration.
- Windows Firewall management.
- NTFS and share permissions.
- Network connectivity testing and troubleshooting.

## 8. Security Considerations

- Used private IP addressing for communication between the virtual machines.
- Configured Windows Firewall rules to support SMB traffic.
- Configured share and NTFS permissions to control access to shared resources.
- RDP should be restricted to trusted source IP addresses.
- SMB access should be limited to trusted networks and authorised users.
- Deallocated virtual machines when the lab was not in use to manage Azure costs.

## 9. Future Improvements

- Implement Active Directory Domain Services for centralised authentication.
- Integrate the file server with a Windows Server domain.
- Implement centralised user and group-based access control.
- Configure auditing of shared-folder access.
- Implement automated server backups.
- Explore Azure Monitor for infrastructure monitoring.

## 10. Author

**Walter Wodya**

Applied IT Student | Aspiring Cloud and Infrastructure Engineer

**GitHub:** [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)
- Configured the folder as an SMB network share.

### 4. Network and Firewall Configuration

- Enabled the relevant Windows File and Printer Sharing firewall rules.
- Allowed SMB communication between the virtual machines.
- Used TCP port 445 to verify SMB connectivity.

Connectivity test:

```powershell
Test-NetConnection 10.0.1.4 -Port 445
```

### 5. Access Control and Permissions

- Configured SMB share permissions.
- Configured NTFS Modify permissions for the `azureuser` account.
- Ensured the client could access and modify shared files according to the configured permissions.

### 6. Client Access and Testing

From VM2, I accessed the shared folder using:

```text
\\10.0.1.4\SharedFiles
```

I performed the following tests:
- Opened the shared folder from the client machine.
- Created a new file named `VM2-Test.txt`.
- Edited the existing `Welcome.txt` file.
- Verified the changes from the file server.

## Testing and Validation

The following tests confirmed that the file-sharing environment was working:

| Test | Expected Result | Outcome |
|---|---|---|
| SMB connectivity | TCP port 445 reachable | Successful |
| Shared folder access | VM2 opens VM1 share | Successful |
| File creation | New file appears on VM1 | Successful |
| File modification | Changes appear on VM1 | Successful |

## Technical Skills Demonstrated

- **Microsoft Azure:** Virtual Machines, Resource Groups and Virtual Networks.
- **Networking:** IP addressing, subnetting and private network communication.
- **Windows Server:** File Server role and server administration.
- **PowerShell:** Windows feature installation and network testing.
- **File Sharing:** SMB configuration and network shares.
- **Security:** Windows Firewall, NTFS permissions and access control.
- **Troubleshooting:** Network connectivity and file-sharing validation.

## Security and Cost Considerations

- Restricted Remote Desktop Protocol (RDP) access to trusted source IP addresses.
- Used private IP addresses for communication between virtual machines.
- Configured file-sharing permissions to control access.
- Deallocated virtual machines when the lab was not in use.
- Reviewed associated disks and public IP resources to manage Azure costs.
- Redacted sensitive account and subscription information from public screenshots.

## Project Evidence

Screenshots documenting the deployment, configuration, testing and successful file-sharing operations are available in the `screenshots/` directory.

## Author

**Walter Wodya**

Applied Information Technology Student  
ISBAT University — Uganda

GitHub: [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)
