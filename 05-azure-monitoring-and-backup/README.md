# 05 – Azure Monitoring and Backup

## Project Overview

This project demonstrates the configuration and exploration of Azure monitoring and backup services using Microsoft Azure.

The project focuses on Azure Monitor, Recovery Services Vault, backup policy configuration, backup health metrics, and vault security settings.

The implementation uses Azure's built-in monitoring capabilities and a Recovery Services vault without deploying a virtual machine or enabling paid workload protection.

## Project Objectives

- Explore Azure Monitor Activity Logs.
- Inspect Azure Monitor metrics.
- Create an Azure Recovery Services vault.
- Review standard and enhanced backup policies.
- Examine backup retention and scheduling configurations.
- Verify backup protection status.
- Review Recovery Services vault security settings.
- Explore Azure Monitor alert rule configuration.

## Technologies and Services

- Microsoft Azure
- Azure Monitor
- Azure Activity Log
- Azure Monitor Metrics
- Azure Recovery Services Vault
- Azure Backup
- Azure Backup Policies
- Azure Backup Health Events
- Azure Alert Rules
- Azure Resource Manager

## Architecture Overview

The project uses Azure Monitor to inspect subscription activity and backup health metrics, while a Recovery Services vault provides the backup management infrastructure.

**Architecture flow:**

Azure Subscription → Azure Monitor → Activity Log and Metrics

Azure Subscription → Recovery Services Vault → Backup Policies → Backup Protection Management

## Resource Configuration

| Resource | Configuration |
|---|---|
| Resource Group | `monitoring-backup-rg` |
| Recovery Services Vault | `monitoring-backup-vault` |
| Region | South Africa North |
| Subscription | Azure for Students |
| Soft Delete | Enabled – Always On |
| Encryption | Microsoft-managed key |
| Vault Security Level | Good |

## Implementation

### 1. Resource Group Creation

Created a dedicated resource group named `monitoring-backup-rg` in South Africa North to organise the monitoring and backup project resources.

### 2. Azure Monitor Activity Log

Accessed Azure Monitor Activity Log to inspect subscription-level management operations.

The Activity Log provides visibility into administrative events such as resource creation, updates, and deletion operations.

### 3. Azure Monitor Metrics

Explored Azure Monitor Metrics and inspected the Recovery Services vault's Backup Health Events metric.

- Resource: `monitoring-backup-vault`
- Metric: Backup Health Events
- Aggregation: Count
- Time range: Last 24 hours
- Observed value: 0 events

This demonstrated how backup health metrics can be inspected through Azure Monitor.

### 4. Recovery Services Vault

Created a Recovery Services vault named `monitoring-backup-vault`.

The vault provides the management infrastructure for Azure Backup and supports different backup workload types.

### 5. Backup Policy Review

Inspected the available backup policies:

- `DefaultPolicy` – Standard Azure Virtual Machine.
- `EnhancedPolicy` – Enhanced Azure Virtual Machine.
- `HourlyLogBackup` – SQL Server in Azure VM.

The DefaultPolicy configuration showed:

| Setting | Observed configuration |
|---|---|
| Backup frequency | Daily |
| Backup time | 10:30 PM |
| Time zone | UTC |
| Instant restore retention | 2 days |
| Daily backup retention | 30 days |
| Weekly retention | Not configured |
| Monthly retention | Not configured |

The existing policy was inspected without modifying it.

### 6. Backup Protection Verification

Reviewed the Backup Items section of the Recovery Services vault.

The portal displayed zero protected items across the listed workload categories.

No virtual machine or other workload was enrolled for backup during this project.

### 7. Recovery Services Vault Security

Reviewed the vault's security configuration.

Observed settings included:

- Soft Delete: Enabled – Always On.
- Encryption: Enabled using Microsoft-managed keys.
- Security Level: Good.
- Immutable Vault: Not enabled.
- Multi-User Authorization: Disabled.

Soft Delete provides an additional layer of protection against accidental deletion of backup data.

### 8. Azure Monitor Alert Rules

Inspected Azure Monitor Alert Rules and explored the alert creation workflow.

Reviewed the subscription-level Activity Log alert scope and the alert configuration sections.

No alert rule was deployed.

## Screenshot Evidence

### Resource Group

![Resource Group Overview](screenshots/01-resource-group-overview.png)

### Azure Monitor Activity Log

![Azure Activity Log](screenshots/02-azure-activity-log.png)

### Azure Monitor Metrics

![Azure Monitor Metrics](screenshots/03-azure-monitor-metrics.png)

### Recovery Services Vault

![Recovery Services Vault](screenshots/04-recovery-services-vault-overview.png)

### Azure Backup Policies

![Azure Backup Policies](screenshots/05-azure-backup-policies.png)

### Default Backup Policy Configuration

![Default Backup Policy](screenshots/06-default-backup-policy-configuration.png)

### Backup Protection Status

![Backup Items](screenshots/07-backup-protected-items-status.png)

### Vault Security Settings

![Vault Security Settings](screenshots/08-recovery-vault-security-settings.png)

### Azure Monitor Alert Rules

![Azure Alert Rules](screenshots/09-azure-monitor-alert-rules.png)

## Security Considerations

- Used a dedicated resource group to organise project resources.
- Reviewed backup security settings.
- Verified that Soft Delete was enabled.
- Inspected backup policies without modifying existing configurations.
- Did not expose backup credentials or sensitive access information.
- Did not enable workload protection or create unnecessary backup storage costs.

## Project Results

Successfully created and inspected an Azure Recovery Services vault and explored Azure monitoring capabilities.

The project demonstrated:

- Subscription activity monitoring.
- Backup health metric inspection.
- Recovery Services vault configuration.
- Backup policy and retention configuration review.
- Backup protection status verification.
- Backup vault security inspection.
- Alert rule configuration exploration.

**Note:** This project demonstrates backup infrastructure configuration and policy inspection. It does not demonstrate a completed VM backup or recovery operation because no workload was protected.

## Skills Demonstrated

- Azure Monitor administration.
- Azure Activity Log monitoring.
- Azure Metrics exploration.
- Azure Backup administration.
- Recovery Services Vault configuration.
- Backup policy management.
- Backup retention concepts.
- Cloud security configuration.
- Azure resource management.

## Future Improvements

- Deploy a test virtual machine when budget permits.
- Enable VM backup and perform a test recovery.
- Configure Activity Log alert rules.
- Create monitoring dashboards.
- Explore backup job monitoring and reporting.
- Investigate backup recovery testing procedures.

---

**Author:** Walter Wodya  
**Platform:** Microsoft Azure  
**Project:** Azure Monitoring and Backup  
**Portfolio:** [Cloud IT Infrastructure Portfolio](https://github.com/WodyaWalter02-byte/cloud-it-infrastructure-portfolio)
