# Lab 16 – Azure Key Vault & Managed Identities

## Objective

Explore Azure Key Vault and system-assigned managed identities to understand how Azure workloads can authenticate and access secrets without storing application credentials.

## Lab Environment

- Microsoft Azure subscription
- Resource group: `rgSC300KeyVault`
- Azure Key Vault: `kv-sc300-elsa16`
- Key Vault region: North Europe
- Virtual machine: `vm-sc300-lab16`
- VM region: Belgium Central (Availability Zone 2)
- Operating system: Ubuntu Server 24.04 LTS
- VM size: `Standard_B2ls_v2`
- Authentication: SSH public key (RSA)

## Tasks Performed

### Azure Key Vault Configuration

1. Created the resource group `rgSC300KeyVault`.
2. Configured the Key Vault `kv-sc300-elsa16`.
3. Selected North Europe as the deployment region.
4. Selected the Standard pricing tier.
5. Configured the Vault access policy permission model.
6. Enabled soft-delete with a 90-day retention period.
7. Successfully deployed the Key Vault.

### Ubuntu Virtual Machine Deployment

1. Started the creation of an Azure virtual machine.
2. Selected Ubuntu Server 24.04 LTS instead of Windows 11 because Windows licensing eligibility had not been confirmed.
3. Evaluated VM size availability in multiple Azure regions.
4. Selected Belgium Central, Availability Zone 2.
5. Configured the VM `vm-sc300-lab16` using size `Standard_B2ls_v2`.
6. Configured SSH public key authentication using an RSA key pair.
7. Configured the VM without a public IP address or public inbound ports.
8. Enabled a system-assigned managed identity during VM creation.
9. Successfully deployed the virtual machine.

## Challenges and Troubleshooting

### Regional Deployment Restrictions

The initial VM configuration encountered resource availability restrictions in North Europe.

A subsequent attempt in West Europe failed validation with error `RequestDisallowedByAzure`, indicating that the selected region was not accepting new customers for the subscription.

Belgium Central was selected as an alternative region, and the VM deployment was completed successfully.

### Virtual Machine Image and Size Availability

The original lab uses a Windows virtual machine. Because Windows licensing eligibility was not confirmed, Ubuntu Server 24.04 LTS was selected as a Linux-based adaptation.

The `Standard_B2ls_v2` VM size was selected after reviewing available sizes and estimated costs.

### Automatic Shutdown Limitation

The Azure portal indicated that automatic shutdown was not supported in the selected region.

Automatic shutdown was disabled to complete the configuration. Manual deallocation is required after testing to control compute costs.

## Key Learnings

- Azure Key Vault provides a service for storing and controlling access to secrets.
- System-assigned managed identities allow Azure resources to authenticate without application-managed credentials.
- Azure resource availability and deployment eligibility can vary by region and subscription.
- Virtual machine security includes authentication, network exposure, and access permissions.
- VM compute charges can continue while a machine is running, making resource cleanup important.

## Evidence

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_1.png)

*Figure 1 – Azure Key Vault configuration reviewed in North Europe before deployment.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_2.png)

*Figure 2 – Successful deployment of the Azure Key Vault `kv-sc300-elsa16` in the `rgSC300KeyVault` resource group.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_3.png)

*Figure 3 – Successful deployment of the Ubuntu virtual machine `vm-sc300-lab16` in Belgium Central for the Azure Managed Identity lab.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_4.png)
*Figure 4 – System-assigned managed identity successfully enabled on the Azure virtual machine vm-sc300-lab16.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_5.png)
*Figure 5 – Azure Key Vault access policy configured to grant the vm-sc300-lab16 managed identity Get permission for secrets.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_6.png)
*Figure 6 – Successfully acquired an Azure Key Vault access token using the Ubuntu VM's system-assigned managed identity.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_7.png)
*Figure 7 – Successful validation of Azure Key Vault secret retrieval using the system-assigned managed identity of the Ubuntu VM `vm-sc300-lab16`. The KQL-independent REST API test returned HTTP 200 (SUCCESS), confirming authorized access to `Lab16-TestSecret` without storing credentials or exposing the secret value.*

![Conditional Access licensing restriction](screenshots/Lab16_key_vault_8.png)
*Figure 8 – Azure virtual machine vm-sc300-lab16 successfully stopped and deallocated after completing the managed identity and Key Vault access validation, preventing further VM compute charges.*

## Status

**Completed – Core Lab Objectives Successfully Validated**

- **Completed:** Azure Key Vault creation and deployment.
- **Completed:** Ubuntu virtual machine deployment.
- **Completed:** System-assigned managed identity enabled and verified.
- **Completed:** Key Vault test secret creation.
- **Completed:** Key Vault access policy configured with the Get secret permission.
- **Completed:** Managed identity authentication successfully validated.
- **Completed:** Secret retrieval successfully validated through the Azure Key Vault REST API (HTTP 200).
- **Completed:** Virtual machine stopped and deallocated to prevent further compute charges.

**Cost management note:** The VM is deallocated, but associated storage and other retained Azure resources may continue to incur charges.

## SC-300 Exam Topics and Subtopics Covered

- **3. Plan and implement workload identities**
  - **3.1. Plan and implement identities for applications and Azure workloads**
    - Select appropriate identities for Azure workloads, including managed identities.
    - Create managed identities.
    - Assign a managed identity to an Azure resource.
    - Use a managed identity to access other Azure resources (pending validation).

- **Cross-cutting technical skills**
  - Azure Key Vault
  - Azure Virtual Machines
  - SSH key authentication
  - Network security configuration
  - Azure regional deployment troubleshooting

*Note: The lab directly supports SC-300 objective 3.1. Managed identity access to Key Vault remains pending validation.*
