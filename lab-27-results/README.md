
# Lab 27 – Microsoft Sentinel & KQL

## Objective

Explore Microsoft Sentinel, Azure Log Analytics, and Kusto Query Language (KQL) for identity security monitoring, including Microsoft Entra ID audit log ingestion and investigation of identity-related events.

## Lab Environment

- Microsoft Azure subscription
- Microsoft Entra ID tenant
- Resource group: `SentinelLogAnalytics`
- Log Analytics workspace: `TrainSC300`
- Azure region: North Europe
- Microsoft Sentinel
- Microsoft Defender Advanced Hunting
- Kusto Query Language (KQL)

## Tasks Performed

### Log Analytics Workspace Configuration

1. Accessed Microsoft Sentinel in the Azure portal.
2. Started the creation of a Log Analytics workspace.
3. Configured the resource group `SentinelLogAnalytics`.
4. Configured the workspace `TrainSC300`.
5. Selected North Europe as the deployment region.
6. Successfully validated the workspace configuration.
7. Created and deployed the Log Analytics workspace.
8. Added the workspace to Microsoft Sentinel.

### Microsoft Entra ID Data Connector Configuration

1. Accessed the Microsoft Entra ID data connector in Microsoft Sentinel.
2. Reviewed the connector prerequisites and available log categories.
3. Configured Microsoft Entra ID diagnostic settings.
4. Created the diagnostic setting `EntraID-to-Sentinel`.
5. Enabled `AuditLogs`.
6. Selected the Log Analytics workspace as the destination.
7. Saved the diagnostic setting.
8. Verified that the Microsoft Entra ID data connector status was **Connected**.

### Audit Log Generation and Validation

1. Created a test user named `Lab 27 Audit Test`.
2. Verified the user creation event in Microsoft Entra ID Audit Logs.
3. Reviewed the modified properties associated with the event.
4. Accessed Microsoft Defender Advanced Hunting.
5. Selected the Microsoft Sentinel workspace.
6. Executed a KQL query against the `AuditLogs` table.
7. Confirmed that three audit records were returned during testing.

The following KQL query was used:

```kql
AuditLogs
| take 10
```

This query retrieves up to 10 records from the `AuditLogs` table.

## Challenges and Troubleshooting

### Regional Deployment Restriction

The initial deployment attempt encountered an Azure regional eligibility restriction (`RequestDisallowedByAzure`).

North Europe was selected as an alternative region, allowing the workspace to be validated and deployed successfully.

### Sign-in Logs Licensing Limitation

- Reviewed the available Microsoft Entra ID licenses.
- The tenant displayed the message `No account SKUs found`.
- Microsoft Entra ID P1 or P2 licensing was not available for exporting Sign-in Logs.
- Sign-in Logs export was therefore not enabled.
- Continued the lab using Audit Logs.

### Microsoft Defender Authentication Limitation

- Successfully accessed Microsoft Defender Advanced Hunting earlier in the lab.
- Subsequently encountered authentication error `AADSTS500200` when attempting to return to the portal.
- Verified that the account was configured as a Member in Microsoft Entra ID with a federated personal Microsoft Account identity.
- The subsequent sign-in attempt was rejected because the application did not accept the personal Microsoft account.
- No changes were made to the existing identity or permissions.
- Previously completed KQL queries and log ingestion validation were retained as evidence.

**Outcome:** The additional User IDs query specified in the original lab instructions was not completed because of the subsequent authentication limitation.

## Key Learnings

- Microsoft Sentinel uses Log Analytics workspaces to store and query security data.
- Microsoft Entra ID diagnostic settings can forward audit logs to a Log Analytics workspace.
- Data connector configuration and log ingestion can be validated independently.
- Audit Logs provide visibility into identity-related administrative activities.
- KQL enables security data to be queried and investigated.
- Exporting Sign-in Logs requires appropriate Microsoft Entra ID licensing.
- Azure resource deployment can be affected by regional and subscription restrictions.
- Personal Microsoft accounts and organizational identities can have different authentication requirements.

## Evidence

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_1.png)

*Figure 1 – Successfully validated a Log Analytics workspace configuration in North Europe for Microsoft Sentinel.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_2.png)

*Figure 2 – Successfully deployed an Azure Log Analytics workspace in North Europe.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_3.png)

*Figure 3 – Successfully enabled Microsoft Sentinel on the TrainSC300 Log Analytics workspace.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_4.png)

*Figure 4 – Microsoft Sentinel workspace successfully connected to the Microsoft Defender portal.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_5.png)

*Figure 5 – Configuring Microsoft Entra ID diagnostic settings to forward AuditLogs to the Microsoft Sentinel Log Analytics workspace.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_6.png)

*Figure 6 – Verifying the creation of a test user through Microsoft Entra ID audit logs and modified properties.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_7.png)

*Figure 7 – Executing a KQL query against the AuditLogs table in Microsoft Defender Advanced Hunting.*

![Log Analytics workspace configuration](screenshots/Lab27Sentinel_8.png)

*Figure 8 – Microsoft Entra ID data connector successfully connected to Microsoft Sentinel, with Audit Logs enabled.*

## Status

**Core Objectives Completed | Additional Tasks Deferred**
- **Completed:** Log Analytics workspace deployment and Microsoft Sentinel integration.
- **Completed:** Microsoft Entra ID data connector configuration and connection validation.
- **Completed:** Audit Logs ingestion, test event generation, and KQL query execution.
- **Deferred:** Sign-in Logs export due to unavailable Microsoft Entra ID P1/P2 licensing.
- **Deferred:** Additional User IDs KQL query due to Microsoft Defender authentication restrictions (AADSTS500200).

The core configuration and audit log validation were successfully completed. The remaining tasks and their technical limitations are documented in the Challenges and Troubleshooting section.

## SC-300 Exam Topics and Subtopics Covered

- **1. Implement and manage user identities**
  - **1.2. Create, configure, and manage Microsoft Entra identities**
    - Create and manage users.

- **2. Implement authentication and access management**
  - **2.3. Manage risk by using Microsoft Entra ID Protection** (indirectly related)
    - Identity monitoring and investigation concepts.

- **Cross-cutting technical skills**
  - Microsoft Entra ID Audit Logs
  - Diagnostic Settings and Log Analytics
  - Microsoft Sentinel integration
  - Microsoft Defender Advanced Hunting
  - Kusto Query Language (KQL)

*Note: Microsoft Sentinel integration is complementary to the SC-300 exam objectives and is not a standalone exam objective.*
