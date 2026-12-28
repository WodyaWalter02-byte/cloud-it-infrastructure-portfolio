# Project 03: Azure Virtual Network and Network Security

## 1. Project Overview

This project demonstrates how to design and configure a segmented Azure Virtual Network (VNet) using subnets and Network Security Groups (NSGs).

The project focuses on separating web-facing resources from management resources and controlling inbound network traffic through security rules.

The infrastructure was configured using the Microsoft Azure Portal under an Azure for Students subscription.

## 2. Project Objectives

- Create an Azure Virtual Network.
- Configure an IPv4 address space.
- Segment the VNet into dedicated subnets.
- Create Network Security Groups.
- Configure HTTP and HTTPS inbound access.
- Restrict RDP access to a trusted public IP address.
- Associate NSGs with their respective subnets.
- Verify the final network configuration.

## 3. Technologies and Services Used

- Microsoft Azure
- Azure Virtual Network
- Azure Subnets
- Network Security Groups
- IPv4 addressing and CIDR notation
- TCP/IP
- Azure Portal

## 4. Resource Group Configuration

**Resource Group:** `network-security-rg`  
**Region:** South Africa North  
**Subscription:** Azure for Students

The resource group was created to organize the network infrastructure resources for this project.

![Azure resource group overview](./01-resource-group-overview.png)

## 5. Virtual Network Configuration

**Virtual Network:** `secure-vnet`  
**Address Space:** `10.0.0.0/16`  
**Region:** South Africa North

The virtual network provides the private network address space used by the project's subnets.

![Azure virtual network overview](./02-virtual-network-overview.png)

## 6. Subnet Configuration

The virtual network was divided into two subnets to separate web infrastructure from management resources.

| Subnet | IPv4 Address Range | Network Security Group |
|---|---|---|
| web-subnet | 10.0.1.0/24 | web-nsg |
| management-subnet | 10.0.2.0/24 | management-nsg |

Each subnet provides a separate address range for resources that may be deployed in the future.

![Azure subnet configuration](./03-subnet-configuration.png)

## 7. Network Security Group Configuration

Network Security Groups were created to control inbound traffic at the subnet level.

### 7.1 Web Network Security Group

**Name:** `web-nsg`  
**Associated subnet:** `web-subnet`

The following inbound rules were configured:

| Rule Name | Protocol | Destination Port | Action |
|---|---|---:|---|
| Allow-HTTP | TCP | 80 | Allow |
| Allow-HTTPS | TCP | 443 | Allow |

These rules permit inbound HTTP and HTTPS traffic to resources placed in the web subnet.

![Web NSG overview](./04-web-nsg-overview.png)

![Web NSG inbound security rules](./05-web-nsg-inbound-rules.png)

### 7.2 Management Network Security Group

**Name:** `management-nsg`  
**Associated subnet:** `management-subnet`

The following inbound rule was configured:

| Rule Name | Protocol | Destination Port | Action |
|---|---|---:|---|
| Allow-RDP-Trusted-IP | TCP | 3389 | Allow |

The source was restricted to a trusted public IP address using a `/32` CIDR range. This limits the rule to one IPv4 address instead of allowing RDP from all public addresses.

![Management NSG overview](./06-management-nsg-overview.png)

![Management NSG inbound security rules](./07-management-nsg-inbound-rules.png)

## 8. NSG and Subnet Associations

Each Network Security Group was associated with its corresponding subnet.

- `web-nsg` → `web-subnet`
- `management-nsg` → `management-subnet`

This applies the configured network security rules to resources deployed within the respective subnets.

![NSG subnet associations](./08-nsg-subnet-associations.png)

## 9. Verification

The following configuration checks were completed:

- Confirmed the VNet address space was `10.0.0.0/16`.
- Confirmed that the VNet contained two subnets.
- Verified the web NSG HTTP and HTTPS inbound rules.
- Verified the management NSG restricted RDP inbound rule.
- Confirmed that both NSGs were associated with their intended subnets.

The configuration was verified in the Azure Portal. No virtual machines were deployed, so actual network connectivity and application traffic were not tested.

## 10. Security Considerations

- Separated web and management resources into different subnets.
- Used NSGs to control inbound network traffic.
- Allowed only the required web ports in the web NSG.
- Restricted RDP access to a trusted public IP address.
- Avoided allowing RDP access from all public IP addresses.

The trusted public IP may change. If it changes, the RDP security rule should be updated.

## 11. Project Outcome

Successfully configured an Azure Virtual Network with two subnets and separate Network Security Groups.

This project demonstrates practical knowledge of:

- Azure virtual networking.
- IPv4 address planning.
- Subnet segmentation.
- Network Security Group configuration.
- Inbound traffic filtering.
- Restricted administrative access.
- Subnet-level security associations.

## 12. Future Improvements

- Deploy a web server into the web subnet.
- Deploy a management virtual machine into the management subnet.
- Test HTTP and HTTPS connectivity.
- Test restricted RDP access.
- Explore Azure Bastion for secure administration.
- Implement network monitoring and traffic diagnostics.

## 13. Author

**Walter Wodya**

Applied IT Student | Cloud and Infrastructure Enthusiast

GitHub: [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)

Repository: [Cloud IT Infrastructure Portfolio](https://github.com/WodyaWalter02-byte/cloud-it-infrastructure-portfolio)
