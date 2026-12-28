
# Lab 27 – Microsoft Sentinel & KQL

## Objective

Explore Microsoft Sentinel, Azure Log Analytics, and Kusto Query Language (KQL) for identity security monitoring.

## Lab Environment

- Microsoft Azure subscription
- Azure Log Analytics
- Microsoft Sentinel (configuration in progress)

## Tasks Performed

### 1. Log Analytics Workspace Configuration

1. Accessed Microsoft Sentinel in the Azure portal.
2. Started the creation of a Log Analytics workspace.
3. Configured the resource group `SentinelLogAnalytics`.
4. Configured the workspace `TrainSC300`.
5. Selected North Europe as the deployment region.
6. Successfully validated the workspace configuration.
7. Created and deployed the Log Analytics workspace.
8. Added the workspace to Microsoft Sentinel.

## Challenges and Troubleshooting

### Regional Deployment Restriction

The initial deployment attempt encountered an Azure regional eligibility restriction (`RequestDisallowedByAzure`).

North Europe was selected as an alternative region, and the workspace configuration passed validation.

## Key Learnings

- Microsoft Sentinel uses Log Analytics workspaces to store and query security data.
- Azure resource deployment depends on regional availability and subscription eligibility.
- Workspace pricing depends on data ingestion and retention.
- Azure deployment errors can be investigated before creating resources.

## Evidence


![Log Analytics workspace configuration](screenshots/Lab27Sentinel_1.png)

*Figure 1 – Successfully validated a Log Analytics workspace configuration in North Europe for Microsoft Sentinel.*


![Log Analytics workspace configuration](screenshots/Lab27Sentinel_2.png)

*Figure 2 – Successfully deployed an Azure Log Analytics workspace in North Europe.*


![Log Analytics workspace configuration](screenshots/Lab27Sentinel_3.png)

*Figure 3 – Successfully enabled Microsoft Sentinel on the TrainSC300 Log Analytics workspace.*


![Log Analytics workspace configuration](screenshots/Lab27Sentinel_4.png)

Figure 4 – Microsoft Sentinel workspace successfully connected to the Microsoft Defender portal.

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_5.png)

Figure 5 – Configuring Microsoft Entra ID diagnostic settings to forward AuditLogs to the Microsoft Sentinel Log Analytics workspace.


![Log Analytics workspace configuration](screenshots/Lab27Sentinel_6.png)

Figure 6 – Verifying the creation of a test user through Microsoft Entra ID audit logs and modified properties.

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_7.png)

Figure 7 – Executing a KQL query against the AuditLogs table in Microsoft Defender Advanced Hunting to validate log ingestion.


## Status

In Progress – Workspace configuration validated; deployment and Microsoft Sentinel integration pending.



## SC-300 Exam Topics and Subtopics Covered

- **1. Implement and manage user identities**
  - **1.2. Create, configure, and manage Microsoft Entra identities**
    - Create and manage users.

- **2. Implement authentication and access management**
  - **2.3. Manage risk by using Microsoft Entra ID Protection** (indirectly related)
    - Monitor and investigate identity-related risks.

- **Cross-cutting technical skills**
  - Microsoft Entra ID Audit Logs
  - Diagnostic Settings and Log Analytics
  - Microsoft Sentinel integration
  - Microsoft Defender Advanced Hunting
  - Kusto Query Language (KQL)

*Note: Microsoft Sentinel integration is complementary to the SC-300 exam objectives and is not a standalone exam objective.*
