# Project 03: Azure Virtual Network and Network Security

## 1. Project Overview

This project demonstrates the configuration of a segmented Azure Virtual Network (VNet) with dedicated subnets and Network Security Groups (NSGs).

The objective was to create separate network segments for web-facing resources and management resources, then apply inbound security rules to control network traffic.

The project was implemented using the Microsoft Azure Portal.

## 2. Project Objectives

- Create and configure an Azure Virtual Network.
- Divide the virtual network into separate subnets.
- Configure Network Security Groups.
- Allow HTTP and HTTPS traffic to the web subnet.
- Restrict Remote Desktop Protocol (RDP) access to a trusted public IP.
- Associate NSGs with their respective subnets.
- Verify the network and security configuration.

## 3. Technologies Used

- Microsoft Azure
- Azure Virtual Network
- Azure Subnets
- Network Security Groups (NSGs)
- IPv4 Addressing
- TCP/IP
- Azure Portal

## 4. Network Architecture

The virtual network was designed with two separate subnets:

**Virtual Network:** `secure-vnet`  
**Address Space:** `10.0.0.0/16`  
**Resource Group:** `network-security-rg`  
**Region:** South Africa North

### Subnet Design

| Subnet | Address Range | Network Security Group |
|---|---|---|
| web-subnet | 10.0.1.0/24 | web-nsg |
| management-subnet | 10.0.2.0/24 | management-nsg |

## 5. Network Security Configuration

### Web Network Security Group

**NSG Name:** `web-nsg`

The following inbound security rules were configured:

| Rule | Protocol | Port | Action |
|---|---|---|---|
| Allow-HTTP | TCP | 80 | Allow |
| Allow-HTTPS | TCP | 443 | Allow |

The web NSG was associated with `web-subnet`.

### Management Network Security Group

**NSG Name:** `management-nsg`

The following inbound security rule was configured:

| Rule | Protocol | Port | Action |
|---|---|---|---|
| Allow-RDP-Trusted-IP | TCP | 3389 | Allow |

RDP access was restricted to a specific trusted public IP address using a `/32` CIDR range.

The management NSG was associated with `management-subnet`.

## 6. Implementation Process

The project was implemented through the following steps:

1. Created the `network-security-rg` resource group.
2. Created the `secure-vnet` virtual network.
3. Configured the virtual network address space as `10.0.0.0/16`.
4. Created `web-subnet` using `10.0.1.0/24`.
5. Created `management-subnet` using `10.0.2.0/24`.
6. Created the `web-nsg` Network Security Group.
7. Configured inbound HTTP and HTTPS rules.
8. Created the `management-nsg` Network Security Group.
9. Configured restricted RDP access.
10. Associated each NSG with its respective subnet.
11. Verified the subnet configurations, inbound rules and NSG associations.

## 7. Project Evidence and Screenshots

Screenshots documenting the Azure configuration are stored in this project folder.

- `01-resource-group-overview.png` – Resource group configuration.
- `02-virtual-network-overview.png` – Virtual network overview.
- `03-web-subnet.png` – Web subnet configuration.
- `04-management-subnet.png` – Management subnet configuration.
- `05-web-nsg-overview.png` – Web NSG overview.
- `06-web-nsg-inbound-rules.png` – HTTP and HTTPS inbound rules.
- `07-management-nsg-overview.png` – Management NSG overview.
- `08-management-nsg-inbound-rules.png` – Restricted RDP inbound rule.
- `09-nsg-subnet-associations.png` – NSG and subnet associations.

## 8. Security Considerations

- Segmented the virtual network into separate web and management subnets.
- Applied Network Security Groups to control inbound traffic.
- Allowed only the required web ports in the web subnet's NSG.
- Restricted RDP access to a trusted public IP address.
- Avoided exposing RDP access to all public IP addresses.

The trusted public IP used for RDP access may change. If it changes, the NSG rule should be updated accordingly.

## 9. Project Outcome

Successfully configured an Azure Virtual Network with two subnets and separate Network Security Groups.

The configuration demonstrates:

- Virtual network segmentation.
- IPv4 subnet planning.
- Network Security Group configuration.
- Inbound traffic filtering.
- Restricted administrative access.
- Subnet-level NSG association.

No virtual machines were deployed in this project. Therefore, actual network connectivity and application traffic were not tested.

## 10. Future Improvements

- Deploy a web server into the web subnet.
- Deploy a management virtual machine into the management subnet.
- Test HTTP and HTTPS connectivity.
- Test restricted RDP access.
- Explore Azure Bastion for secure administrative access.
- Configure network monitoring and traffic diagnostics.

## 11. Author

**Walter Wodya**  
Applied IT Student | Cloud and Infrastructure Enthusiast

GitHub: [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)
