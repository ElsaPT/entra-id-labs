# Lab 16 – Using Azure Key Vault for Managed Identities

## Objective

Practise using managed identities to securely access secrets stored in Azure Key Vault.

## Lab Scenario

Your organization uses Azure virtual machines to run applications that require access to protected credentials.

You need to configure an Azure Key Vault and allow a virtual machine to retrieve secrets using its managed identity.

## Exercises

### Exercise 1 – Create an Azure Key Vault

1. Access the Azure portal.
2. Create a resource group for the lab.
3. Create an Azure Key Vault.
4. Review the Key Vault access configuration.

### Exercise 2 – Create a Virtual Machine

1. Deploy a Windows virtual machine.
2. Configure the virtual machine administrator credentials.
3. Enable a system-assigned managed identity.
4. Verify the virtual machine deployment.

### Exercise 3 – Create a Secret

1. Open the Azure Key Vault.
2. Create a new secret.
3. Configure the secret name and value.
4. Verify that the secret is available.

### Exercise 4 – Grant Key Vault Access

1. Review Key Vault access policies.
2. Create an access policy for the virtual machine identity.
3. Configure permissions to access secrets.
4. Verify the policy assignment.

### Exercise 5 – Retrieve a Secret Using PowerShell

1. Connect to the virtual machine.
2. Open PowerShell.
3. Request an access token using the managed identity.
4. Use the token to request a secret from Azure Key Vault.
5. Verify the returned secret information.

## Official Lab Instructions

[View Lab 16](https://microsoftlearning.github.io/SC-300-Identity-and-Access-Administrator/Instructions/Labs/Lab_16_UsingAzureKeyVaultForManagedIdentities.html)

## Status

Not started
