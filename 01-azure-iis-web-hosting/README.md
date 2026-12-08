# Azure Web Hosting Using Windows Server and IIS

**Category:** Cloud Infrastructure  
**Platform:** Microsoft Azure  
**Technologies:** Windows Server, IIS, Azure Virtual Machines, NSG, Windows Firewall, HTML

## 1. Project Overview

This project demonstrates the deployment and configuration of a Windows Server virtual machine in Microsoft Azure to host a custom website using Internet Information Services (IIS).

The objective was to gain practical experience in cloud infrastructure deployment, Windows Server administration, network security configuration and web server management.

## 2. Architecture

The solution follows this traffic flow:

**Client Browser → Azure Public IP → Network Security Group → Windows Firewall → IIS Web Server → Custom HTML Website**

![Azure IIS Web Hosting Architecture](architecture.png)

## 3. Technologies Used

- Microsoft Azure
- Azure Virtual Machines
- Windows Server
- Internet Information Services (IIS)
- Network Security Groups (NSG)
- Windows Defender Firewall
- Remote Desktop Protocol (RDP)
- HTML

## 4. Implementation Steps

### Step 1: Deploy Azure Virtual Machine
Created and deployed a Windows Server virtual machine in Microsoft Azure.

### Step 2: Connect to Windows Server
Established a remote connection to the virtual machine using Remote Desktop Protocol (RDP).

### Step 3: Install IIS
Used Server Manager and the Add Roles and Features wizard to install the Internet Information Services web server role.

### Step 4: Configure Network Security
Configured the Azure Network Security Group to allow inbound HTTP traffic through TCP port 80.

### Step 5: Configure Windows Firewall
Configured Windows Defender Firewall to permit the required HTTP traffic.

### Step 6: Create Website Files
Created a custom HTML website and placed the website files in the IIS web root directory.

### Step 7: Configure IIS Website
Used IIS Manager to configure the website and its HTTP binding.

### Step 8: Start and Test Website
Started the website and tested external accessibility through the virtual machine's public IP address.

## 5. Project Evidence

The following screenshots document the implementation process.

### Azure Infrastructure
![VM Overview](01-vm-overview.png)

### Windows Server Administration
![Server Manager](02-server-manager.png)

### Installing Server Roles
![Add Roles](03-add-roles.png)

### IIS Installation
![IIS Installation](04-iis-installation.png)

![IIS Installed](05-iis-installed.png)

### Network Security Configuration
![NSG Overview](06-nsg-overview.png)

![Inbound Rules](07-inbound-rules.png)

![Public IP Test](08-public-ip-test.png)

![Firewall Configuration](09-firewall-configuration.png)

### IIS Configuration and Website Deployment
![IIS Manager](10-iis-manager.png)

![Website Files](11-website-files.png)

![Website Configuration](12-website-configuration.png)

![Website Started](13-website-started.png)

### Final Result
![Live Website](14-live-website.png)

## 6. Results

Successfully deployed a Windows Server virtual machine in Microsoft Azure and configured IIS to host a custom HTML website.

Verified that the website could be accessed externally using the virtual machine's public IP address over HTTP.

## 7. Skills Demonstrated

- Azure virtual machine deployment
- Windows Server administration
- Remote server management using RDP
- IIS installation and configuration
- Azure Network Security Group configuration
- Windows Firewall management
- HTTP connectivity testing
- Website deployment and troubleshooting

## 8. Security Considerations

- Configured inbound HTTP access through the Azure NSG.
- Configured the Windows Firewall to permit HTTP traffic.
- Used RDP for remote server administration.

**Future security improvements:** Restrict RDP access to trusted IP addresses, configure HTTPS using an SSL/TLS certificate and consider additional monitoring and access controls.

## 9. Future Improvements

- Configure HTTPS using SSL/TLS.
- Connect a custom domain name.
- Implement Azure Monitor and alerts.
- Automate infrastructure deployment.
- Improve server hardening and security.

## 10. Author

**Walter Wodya**  
Applied IT Student | Aspiring Cloud and Infrastructure Engineer

[GitHub](https://github.com/WodyaWalter02-byte)  
[LinkedIn](https://linkedin.com/in/walter-wodya-503572348)
