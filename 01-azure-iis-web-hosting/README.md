# Azure Web Hosting Using Windows Server and IIS

<sub>Cloud Infrastructure | Microsoft Azure | Windows Server | IIS</sub>

## Project Overview

This project demonstrates the deployment of a Windows Server virtual machine on Microsoft Azure and the configuration of Internet Information Services (IIS) to host a custom HTML website.

The implementation covers cloud infrastructure deployment, remote server administration, network security configuration, web server installation and website publishing.

## Architecture Diagram

![Azure IIS Web Hosting Architecture](architecture.png)

## Architecture

**Client Browser → Azure Public IP → Network Security Group → Windows Firewall → IIS Web Server → Custom HTML Website**

## Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Windows Server
- Internet Information Services (IIS)
- Network Security Groups (NSG)
- Windows Defender Firewall
- Remote Desktop Protocol (RDP)
- HTML

## Implementation

1. Deployed a Windows Server virtual machine in Azure.
2. Connected to the server using Remote Desktop.
3. Installed IIS using Server Manager.
4. Configured inbound HTTP traffic on port 80 through the Network Security Group.
5. Configured Windows Firewall to allow HTTP traffic.
6. Created a custom HTML website.
7. Configured and started the website through IIS Manager.
8. Tested external website accessibility using the Azure VM public IP address.

## Project Evidence

The following screenshots document the implementation process.

| Implementation | Evidence |
|---|---|
| Virtual machine deployment | [VM Overview](01-azure-iis-web-hosting/screenshots/01-vm-overview.png) |
| Server administration | [Server Manager](01-azure-iis-web-hosting/screenshots/02-server-manager.png) |
| Roles and features | [Add Roles](01-azure-iis-web-hosting/screenshots/03-add-roles.png) |
| IIS installation | [IIS Installation](01-azure-iis-web-hosting/screenshots/04-iis-installation.png) |
| IIS installed | [IIS Installed](01-azure-iis-web-hosting/screenshots/05-iis-installed.png) |
| Network security | [NSG Overview](01-azure-iis-web-hosting/screenshots/06-nsg-overview.png) |
| Inbound rules | [Inbound Rules](01-azure-iis-web-hosting/screenshots/07-inbound-rules.png) |
| Public IP testing | [Public IP Test](01-azure-iis-web-hosting/screenshots/08-public-ip-test.png) |
| Firewall | [Firewall Configuration](01-azure-iis-web-hosting/screenshots/09-firewall-configuration.png) |
| IIS management | [IIS Manager](01-azure-iis-web-hosting/screenshots/10-iis-manager.png) |
| Website files | [Website Files](01-azure-iis-web-hosting/screenshots/11-website-files.png) |
| Website configuration | [IIS Website Configuration](01-azure-iis-web-hosting/screenshots/12-website-configuration.png) |
| Website started | [Website Started](01-azure-iis-web-hosting/screenshots/13-website-started.png) |
| Final result | [Live Website](01-azure-iis-web-hosting/screenshots/14-live-website.png) |

## Results

Successfully deployed and configured an IIS web server on an Azure Windows Server virtual machine.

The custom HTML website was accessible through the virtual machine's public IP address, demonstrating successful cloud deployment and web hosting.

## Skills Demonstrated

- Cloud infrastructure deployment
- Windows Server administration
- Azure VM management
- IIS web server configuration
- Network security configuration
- Firewall management
- Website deployment and troubleshooting

## Future Improvements

- Implement HTTPS using SSL/TLS.
- Configure a custom domain.
- Implement Azure monitoring and alerts.
- Automate deployment and configuration.

## Author

**Walter Wodya**

Applied IT Student | Aspiring Cloud and Infrastructure Engineer

[GitHub](https://github.com/WodyaWalter02-byte)
