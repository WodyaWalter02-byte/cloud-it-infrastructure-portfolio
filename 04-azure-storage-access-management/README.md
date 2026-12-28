# Project 04: Azure Storage and Access Management

## 1. Project Overview

This project demonstrates the implementation of Azure Storage and access management using Microsoft Azure.

The objective was to create a secure Azure Storage Account, configure Blob Storage, upload files into a private container, and manage access permissions using Azure Role-Based Access Control (RBAC).

The project also explores Shared Access Signature (SAS) settings and different methods of controlling access to Azure storage resources.

All configurations were performed through the Microsoft Azure Portal.

## 2. Project Objectives

- Create and configure an Azure Storage Account.
- Configure Azure Blob Storage.
- Create a private Blob container.
- Upload and manage files in Azure Blob Storage.
- Configure access permissions using Azure RBAC.
- Assign the Storage Blob Data Reader role.
- Verify storage access permissions.
- Understand Shared Access Signature (SAS) access controls.
- Apply basic cloud storage security practices.

## 3. Technologies and Services Used

- Microsoft Azure
- Azure Storage Account
- Azure Blob Storage
- Azure Role-Based Access Control (RBAC)
- Storage Blob Data Reader
- Shared Access Signature (SAS)
- Azure Portal
- Locally Redundant Storage (LRS)

## 4. Resource Group Configuration

**Resource Group:** `storage-access-rg`  
**Region:** South Africa North

A dedicated resource group was created to organize the storage resources used in this project.

![Azure resource group overview](./01-resource-group-overview.png)

## 5. Storage Account Configuration

An Azure Storage Account was created to provide cloud-based storage for project files.

The account was configured with the following settings:

| Setting | Configuration |
|---|---|
| Resource Group | storage-access-rg |
| Region | South Africa North |
| Performance | Standard |
| Redundancy | Locally Redundant Storage (LRS) |
| Storage Type | General-purpose v2 |

The storage account provides the foundation for storing and managing data using Azure Storage services.

![Azure storage account overview](./02-storage-account-overview.png)

## 6. Azure Blob Storage Configuration

### 6.1 Blob Container Creation

A Blob container named `project-files` was created inside the storage account.

The container was configured with private access, preventing anonymous public access to its contents.

![Azure Blob container overview](./03-blob-container-overview.png)

### 6.2 File Upload

A sample file was uploaded into the `project-files` container to demonstrate cloud file storage.

This demonstrated how files can be stored and managed using Azure Blob Storage.

![Azure Blob file upload](./04-blob-file-upload.png)

## 7. Access Management Using Azure RBAC

Azure Role-Based Access Control (RBAC) was used to manage access to the storage data.

### 7.1 Role Selection

The `Storage Blob Data Reader` role was selected.

This role provides read access to Blob Storage data without granting permission to modify or delete blobs.

![RBAC role selection](./05-rbac-role-selection.png)

### 7.2 Member Assignment

The Storage Blob Data Reader role was assigned to the Azure account used for the project.

The assignment demonstrates how Azure permissions can be granted to individual identities.

![RBAC member assignment](./06-rbac-member-assignment.png)

### 7.3 Role Assignment Verification

The completed role assignment was checked under the storage account's Access Control (IAM) section.

The assigned identity and Storage Blob Data Reader role were verified.

![RBAC role assignment verification](./07-rbac-role-assignment-verification.png)

## 8. Private Container and File Verification

The `project-files` container was revisited to confirm that:

- The container existed.
- The uploaded sample file was visible.
- The container retained private access configuration.

![Private container and file verification](./08-private-container-file-verification.png)

## 9. Shared Access Signature (SAS)

The Shared Access Signature settings page was explored to understand how Azure provides controlled access to storage resources.

SAS can be configured to grant limited access based on:

- Resource scope.
- Permitted operations.
- Start and expiry times.
- Allowed protocols.

The settings were reviewed without generating or sharing a SAS token.

![Shared Access Signature settings](./09-shared-access-signature-settings.png)

## 10. Security Considerations

The following storage security practices were applied or explored:

- Configured the Blob container for private access.
- Used Azure RBAC to manage access to Blob data.
- Assigned a read-only data access role.
- Reviewed Shared Access Signature permissions and expiry settings.
- Used Locally Redundant Storage for the storage account.
- Avoided sharing storage account keys or access tokens.

The project demonstrates the importance of limiting access according to the permissions required by each identity.

## 11. Project Outcome

Successfully created and configured an Azure Storage Account with a private Blob container.

A sample file was uploaded, and Azure RBAC was used to assign and verify read-only Blob data access.

The project provided practical experience in:

- Cloud storage management.
- Azure Blob Storage.
- Storage account configuration.
- Private container management.
- Identity and access management.
- Azure RBAC role assignments.
- Shared Access Signature concepts.
- Cloud data security.

## 12. Future Improvements

- Create additional Blob containers for different data categories.
- Test Blob access using separate user identities.
- Generate a time-limited SAS token in a controlled environment.
- Explore Azure Storage lifecycle management.
- Configure storage monitoring and diagnostic settings.
- Explore Azure Files and Azure File Shares.
- Implement more granular RBAC permissions.

## 13. Author

**Walter Wodya**

Applied IT Student | Cloud and Infrastructure Enthusiast

GitHub: [WodyaWalter02-byte](https://github.com/WodyaWalter02-byte)

Portfolio: [Cloud IT Infrastructure Portfolio](https://github.com/WodyaWalter02-byte/cloud-it-infrastructure-portfolio)
