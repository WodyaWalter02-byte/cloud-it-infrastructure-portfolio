# Azure Windows Server File Sharing Project

## Project Overview

This project demonstrates the deployment and configuration of a Windows Server file-sharing environment using Microsoft Azure.

I built a two-virtual-machine lab in Azure, where one Windows Server virtual machine acts as a central file server while the second virtual machine accesses shared files over a private virtual network.

The project demonstrates practical skills in Windows Server administration, Azure networking, SMB configuration, access control, and infrastructure troubleshooting.

## Architecture

The environment consists of two Windows virtual machines connected through an Azure Virtual Network.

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
| SMB Share Name | `SharedFiles` |
| Network Share Path | `\\10.0.1.4\SharedFiles` |

### Network Architecture

```text
                 Microsoft Azure
                        |
              Azure Virtual Network
                 10.0.0.0/16
                        |
              -------------------
              |                 |
          VM1 Subnet         VM2 Subnet
          10.0.1.0/24        10.0.2.0/24
              |                 |
       VM1-FileServer        VM2-Client
         10.0.1.4
              |
       Windows File Server
              |
       C:\SharedFiles
              |
          SMB Share
              |
       \\10.0.1.4\SharedFiles
                                |
                       Access shared files
                       Create and edit files
```

## Implementation Process

### 1. Azure Network Configuration
- Created an Azure Resource Group.
- Deployed a Virtual Network with the address space `10.0.0.0/16`.
- Created two separate subnets for the file server and client virtual machines.

### 2. Virtual Machine Deployment
- Deployed two Windows Server virtual machines.
- Connected both virtual machines to the same Azure Virtual Network.
- Verified their private IP configurations and network connectivity.

### 3. Windows File Server Configuration

On VM1, I installed the Windows File Server role using PowerShell:

```powershell
Install-WindowsFeature FS-FileServer -IncludeManagementTools
```

I then:
- Created the `C:\SharedFiles` directory.
- Created a `Welcome.txt` test file.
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
