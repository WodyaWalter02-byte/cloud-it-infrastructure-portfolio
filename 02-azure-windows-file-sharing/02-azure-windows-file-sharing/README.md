# Azure Windows Server File Sharing Project

## Overview
Built a two-VM Windows Server file-sharing lab in Microsoft Azure. VM1 hosts an SMB share and VM2 accesses it over the virtual network.

## Architecture
- **Resource group:** `file-sharing-rg`
- **Virtual network:** `file-sharing-vnet` (`10.0.0.0/16`)
- **VM1:** `VM1-FileServer` — `10.0.1.4` — subnet `vm1-subnet`
- **VM2:** `VM2-Client` — `10.0.2.4` — subnet `vm2-subnet`
- **Shared folder:** `C:\SharedFiles`
- **SMB share:** `SharedFiles`
- **UNC path:** `\\10.0.1.4\SharedFiles`

## Implementation
1. Created an Azure virtual network with separate subnets for the two VMs.
2. Deployed two Windows virtual machines.
3. Installed the Windows File Server role on VM1 using `Install-WindowsFeature FS-FileServer -IncludeManagementTools`.
4. Created `C:\SharedFiles` and a `Welcome.txt` test file.
5. Enabled the Windows File and Printer Sharing firewall rules.
6. Created the SMB share and configured NTFS Modify permissions for `azureuser`.
7. Tested SMB connectivity from VM2 with `Test-NetConnection 10.0.1.4 -Port 445`.
8. Opened the share from VM2 and created `VM2-Test.txt`.
9. Edited `Welcome.txt` from VM2 and verified the change on VM1.

## Validation
- SMB TCP port 445 test succeeded.
- VM2 could open the shared folder hosted by VM1.
- A file created from VM2 appeared on VM1.
- A file edited from VM2 showed the updated content on VM1.

## Skills demonstrated
Azure Virtual Machines, virtual networking, subnetting, Windows Server administration, PowerShell, SMB file sharing, Windows Firewall, NTFS permissions, and connectivity troubleshooting.

## Evidence
See the `screenshots/` directory. Screenshots are named in project workflow order.

## Security and cost notes
- The screenshots supplied during the lab may show account identifiers, subscription details, or public IP addresses. **Redact these details before publishing the screenshots publicly.**
- RDP was used for this lab. Restrict RDP to trusted source IPs; do not leave port 3389 open to the whole internet.
- Deallocate both VMs when the lab is not in use. Review disks and public IP resources separately because some resources may continue to incur charges while VMs are stopped.

## Author
WODYA WALTER Applied Information Technology student — ISBAT University, Uganda.
