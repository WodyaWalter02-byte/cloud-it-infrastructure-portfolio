# 05 – Azure Monitoring and Backup

![Microsoft Azure](https://img.shields.io/badge/Microsoft_Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Azure Monitor](https://img.shields.io/badge/Azure_Monitor-Monitoring-blue?style=for-the-badge)
![Azure Backup](https://img.shields.io/badge/Azure_Backup-Data_Protection-green?style=for-the-badge)

## Project Overview

This project demonstrates the configuration and exploration of Microsoft Azure monitoring and backup services.

It focuses on using Azure Monitor to inspect subscription activity and backup health metrics, alongside configuring an Azure Recovery Services vault and reviewing backup policies and security settings.

The project was implemented using Azure for Students, without deploying a virtual machine or enabling workload backup protection.

## Project Objectives

- Explore Azure Monitor and subscription Activity Logs.
- Inspect Azure monitoring metrics.
- Create and configure a Recovery Services vault.
- Review Azure Backup policies.
- Understand backup scheduling and retention settings.
- Verify backup protection status.
- Examine vault security configurations.
- Explore Azure Monitor alert rule configuration.

## Technologies Used

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud platform |
| Azure Monitor | Monitoring and observability |
| Activity Log | Subscription activity tracking |
| Azure Metrics | Monitoring metric data |
| Recovery Services Vault | Backup management |
| Azure Backup | Backup infrastructure |
| Backup Policies | Scheduling and retention |
| Azure Alert Rules | Alert configuration |
| Azure Resource Manager | Resource management |

## Architecture

The project uses Azure Monitor and Recovery Services Vault to demonstrate cloud monitoring and backup management.

```text
             MICROSOFT AZURE
                    |
             Azure Subscription
                    |
          +---------+----------+
          |                    |
      Azure Monitor      Recovery Services
          |                    Vault
     +----+-----+                |
     |          |          +-----+------+
 Activity    Metrics      Backup     Security
   Log                    Policies    Settings
     |          |             |
     +----------+-------------+
                |
         Monitoring and
        Backup Management
```

## Resource Configuration

| Resource | Configuration |
|---|---|
| Resource Group | monitoring-backup-rg |
| Recovery Services Vault | monitoring-backup-vault |
| Region | South Africa North |
| Subscription | Azure for Students |
| Soft Delete | Enabled – Always On |
| Encryption | Microsoft-managed key |
| Vault Security Level | Good |

## Implementation Steps

### 1. Resource Group Creation

Created a dedicated resource group named `monitoring-backup-rg` in South Africa North.

This resource group provides a central location for organising the monitoring and backup infrastructure.

**Screenshot:**

![Resource Group Overview](screenshots/01-resource-group-overview.png)

### 2. Azure Monitor Activity Log

Accessed Azure Monitor Activity Log to inspect subscription-level management events.

The Activity Log provides visibility into administrative operations, including resource creation, updates and deletion.

**Screenshot:**

![Azure Activity Log](screenshots/02-azure-activity-log.png)

### 3. Azure Monitor Metrics

Explored Azure Monitor Metrics and inspected the Backup Health Events metric associated with the Recovery Services vault.

Metric configuration:

| Setting | Value |
|---|---|
| Resource | monitoring-backup-vault |
| Metric | Backup Health Events |
| Aggregation | Count |
| Time range | Last 24 hours |
| Observed value | 0 |

The metric provided an example of how Azure backup health information can be monitored.

**Screenshot:**

![Azure Monitor Metrics](screenshots/03-azure-monitor-metrics.png)

### 4. Recovery Services Vault Creation

Created a Recovery Services vault named `monitoring-backup-vault`.

The vault provides the infrastructure for managing supported Azure Backup workloads.

**Screenshot:**

![Recovery Services Vault](screenshots/04-recovery-services-vault-overview.png)

### 5. Azure Backup Policy Review

Explored the available backup policies in the Recovery Services vault.

The following policies were identified:

| Policy | Workload | Type |
|---|---|---|
| HourlyLogBackup | SQL Server in Azure VM | Workload backup |
| DefaultPolicy | Azure Virtual Machine | Standard |
| EnhancedPolicy | Azure Virtual Machine | Enhanced |

The DefaultPolicy configuration was inspected.

**Observed configuration:**

| Setting | Value |
|---|---|
| Backup frequency | Daily |
| Backup time | 10:30 PM |
| Time zone | UTC |
| Instant restore retention | 2 days |
| Daily retention | 30 days |
| Weekly retention | Not configured |
| Monthly retention | Not configured |

Existing policy settings were reviewed without making changes.

**Screenshot:**

![Azure Backup Policies](screenshots/05-azure-backup-policies.png)

![Default Backup Policy Configuration](screenshots/06-default-backup-policy-configuration.png)

### 6. Backup Protection Verification

Opened the Backup Items section to examine the protection status of supported workloads.

The portal displayed zero protected items across the listed workload categories.

No virtual machine or other workload was enrolled for backup during this project.

**Screenshot:**

![Backup Protection Status](screenshots/07-backup-protected-items-status.png)

### 7. Recovery Services Vault Security

Reviewed the Recovery Services vault security settings.

The following configurations were observed:

| Security Setting | Status |
|---|---|
| Soft Delete | Enabled – Always On |
| Encryption | Enabled – Microsoft-managed key |
| Security Level | Good |
| Immutable Vault | Not enabled |
| Multi-User Authorization | Disabled |

Soft Delete provides additional protection against accidental deletion of backup data.

**Screenshot:**

![Recovery Vault Security Settings](screenshots/08-recovery-vault-security-settings.png)

### 8. Azure Monitor Alert Rules

Explored Azure Monitor Alert Rules and the alert creation workflow.

Reviewed subscription-level Activity Log alert scope and the available configuration sections.

No alert rule was deployed during the project.

**Screenshot:**

![Azure Monitor Alert Rules](screenshots/09-azure-monitor-alert-rules.png)

## Security Considerations

- Used a dedicated resource group for project organisation.
- Reviewed Recovery Services vault security settings.
- Verified that Soft Delete was enabled.
- Inspected backup policy configurations without modifying existing policies.
- Avoided exposing credentials and sensitive access information.
- Avoided enabling workload protection and unnecessary backup storage consumption.

## Results and Verification

Successfully created and inspected an Azure Recovery Services vault and explored Azure monitoring capabilities.

The project demonstrated:

- Subscription activity monitoring using Azure Activity Log.
- Inspection of Azure Backup Health Events metrics.
- Recovery Services vault configuration.
- Backup policy and retention configuration review.
- Backup protection status verification.
- Vault security configuration inspection.
- Azure Monitor alert rule exploration.

**Implementation limitation:** No workload was protected, and no backup or recovery operation was performed. The project demonstrates backup infrastructure configuration and monitoring concepts rather than a completed backup-and-restore exercise.

## Skills Demonstrated

- Azure Monitor administration
- Azure Activity Log monitoring
- Azure Metrics exploration
- Azure Backup administration
- Recovery Services Vault configuration
- Backup policy management
- Backup retention concepts
- Cloud security configuration
- Azure resource management

## Future Improvements

- Deploy a test virtual machine when resources permit.
- Enable VM backup and perform a test recovery.
- Configure Activity Log alert rules.
- Develop Azure monitoring dashboards.
- Explore backup job monitoring and reporting.
- Test backup restoration procedures.

---

**Author:** Walter Wodya

**Platform:** Microsoft Azure

**Project:** 05 – Azure Monitoring and Backup

**Portfolio:** [Cloud IT Infrastructure Portfolio](https://github.com/WodyaWalter02-byte/cloud-it-infrastructure-portfolio)

---

**Author:** Walter Wodya  
**Platform:** Microsoft Azure  
**Project:** Azure Monitoring and Backup  
**Portfolio:** [Cloud IT Infrastructure Portfolio](https://github.com/WodyaWalter02-byte/cloud-it-infrastructure-portfolio)
