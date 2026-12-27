# Lab 13 – Implement and Test a Conditional Access Policy

## Objective

Practice configuring and testing Microsoft Entra Conditional Access policies.

## Lab Environment

- Microsoft Entra ID test tenant
- Microsoft Entra admin center
- Global Administrator account

## Exam Objectives

- Plan, implement, and manage Microsoft Entra Conditional Access policies.

## Tasks Performed

### 1. Conditional Access Assessment

- Accessed the Microsoft Entra admin center.
- Navigated to Conditional Access.
- Reviewed the available policy management options.
- Checked the tenant's licensing requirements.

## Challenges and Troubleshooting

### Conditional Access Licensing Restriction

The Conditional Access policy creation option was unavailable.

The Microsoft Entra admin center displayed a message indicating that the organization did not have sufficient licensing to access the feature.

As a result, the policy creation and testing exercises could not be completed.

No changes were made to the tenant's security configuration.

## Key Learnings

- Conditional Access requires appropriate Microsoft Entra licensing.
- Administrative permissions alone do not grant access to premium features.
- Security Defaults should not be disabled solely to complete a lab.
- Licensing and environment prerequisites should be validated before implementation.

## Evidence

### Conditional Access – Licensing Limitation

screenshots/Lab13_1.png

Verified that Conditional Access policy creation was unavailable due to insufficient Microsoft Entra ID Premium licensing. No security settings were modified.

## Status

Blocked – Microsoft Entra Premium licensing required.
