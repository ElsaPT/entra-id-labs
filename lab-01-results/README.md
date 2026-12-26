
# Lab 01 – Manage User Roles
Practical lab results and screenshots.


## Objective

Practice user management, administrative role assignments, and bulk user creation in Microsoft Entra ID.

## Lab Environment

- Microsoft Entra ID test tenant
- PowerShell 7
- Microsoft Graph PowerShell SDK
- Microsoft Entra Admin Center

## Tasks Completed

### 1. User Management

- Updated an existing test user to Chris Green.
- Reviewed user properties and administrative permissions.

### 2. Role-Based Access Control (RBAC)

- Verified that the test user could not create enterprise applications without administrative privileges.
- Assigned the Application Administrator role.
- Confirmed that the user could access the application creation functionality.
- Removed the administrative role after testing.

### 3. Bulk User Creation

- Prepared a CSV file for bulk user creation.
- Successfully validated the CSV file.
- Encountered an error when submitting the bulk operation.
- Verified administrative permissions and investigated the issue.

### 4. Microsoft Graph PowerShell

- Installed PowerShell 7 and Microsoft Graph PowerShell SDK.
- Connected to Microsoft Graph using delegated permissions.
- Investigated an authentication failure caused by Security Defaults blocking the device code flow.
- Successfully authenticated using interactive authentication.
- Created a test user using New-MgUser.
- Queried users using Get-MgUser.
- Cleared temporary password variables from the PowerShell session.

## Challenges and Troubleshooting

### Bulk User Creation Failure

The CSV file passed validation, but the bulk creation operation failed.

Microsoft Graph PowerShell was used as an alternative to create the test user.

### Authentication Failure

Device code authentication was blocked by Microsoft Entra Security Defaults (error 530035).

The issue was investigated using Microsoft Entra sign-in logs.

Interactive authentication was successfully used instead.

## Key Learnings

- Role-Based Access Control (RBAC)
- Principle of least privilege
- User lifecycle management
- Microsoft Graph PowerShell
- Delegated permissions
- Microsoft Entra Security Defaults
- Authentication troubleshooting
- Sign-in log analysis

## Screenshots

Screenshots documenting the lab execution will be added to the screenshots folder.

## Status

Completed
