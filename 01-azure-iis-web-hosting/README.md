# Azure Web Hosting Using Windows Server and IIS

<sub>Cloud Infrastructure | Microsoft Azure | Windows Server | IIS</sub>

## Project Overview

This project demonstrates the deployment of a Windows Server virtual machine on Microsoft Azure and the configuration of Internet Information Services (IIS) to host a custom HTML website.

The implementation covers cloud infrastructure deployment, remote server administration, network security configuration, web server installation and website publishing.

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

Screenshots documenting the implementation are available below.

| Implementation | Evidence |
|---|---|
| Virtual machine deployment | [VM Overview](screenshots/01-vm-overview.png) |
| Server administration | [Server Manager](screenshots/02-server-manager.png) |
| IIS installation | [IIS Installation](screenshots/04-iis-installation.png) |
| Network security | [NSG Inbound Rules](screenshots/07-inbound-rules.png) |
| Firewall configuration | [Windows Firewall](screenshots/09-firewall-configuration.png) |
| Web server configuration | [IIS Manager](screenshots/10-iis-manager.png) |
| Website deployment | [Website Configuration](screenshots/12-website-configuration.png) |
| Final result | [Live Website](screenshots/14-live-website.png) |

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
