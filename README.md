# ExampleCo Property Services – Azure Administration Project

## Project Overview

This project involved building a small business-style cloud environment using Microsoft Entra ID and Microsoft Azure.

The fictional organisation, ExampleCo Property Services, was used to practise identity administration, security group management, Azure Role-Based Access Control (RBAC), departmental storage permissions and common helpdesk tasks.

The project was completed as a practical home lab to develop skills relevant to entry-level IT support, Azure administration and cybersecurity roles.

This was a training environment, not a production deployment.

## Project Objectives

The main objectives were to:

- Create and manage employee accounts in Microsoft Entra ID.
- Perform bulk user and group membership imports.
- Organise employees using departmental security groups.
- Configure Azure RBAC permissions.
- Provide departmental access to Azure Blob Storage.
- Apply least-privilege access principles.
- Test permitted and denied access.
- Practise common employee onboarding, promotion and offboarding tasks.
- Investigate audit logs and user sign-in activity.

## Technologies Used

- Microsoft Azure
- Microsoft Entra ID
- Azure Blob Storage
- Azure Role-Based Access Control (RBAC)
- Microsoft Entra security groups
- Microsoft Authenticator
- Windows and Microsoft Excel (for CSV preparation and reviewing exported role assignments)

## Environment Overview

| Component | Configuration |
|---|---|
| Fictional organisation | ExampleCo Property Services |
| Azure region | Australia Southeast |
| Subscription | Azure Free Trial |
| Resource group | `exampleco-property-services-RG` |
| Storage account | `excopropertydocs` |
| Storage performance | Standard |
| Replication | Locally redundant storage (LRS) |
| Access tier | Hot |
| Containers | Six departmental/shared containers |
| Identity provider | Microsoft Entra ID |

### Architecture

The Azure resources were organised as follows:

```text
Azure Subscription
└── exampleco-property-services-RG
    └── excopropertydocs (Storage Account)
        ├── customer-service
        ├── finance
        ├── human-resources
        ├── management-reports
        ├── operations
        └── shared
```

Employee accounts and security groups were managed separately in Microsoft Entra ID. Group-based Azure RBAC assignments connected those identities to the relevant Azure resources.

No virtual machines, virtual networks or databases were deployed for this project.

## Microsoft Entra ID Administration

Twenty fictional employee accounts were created using Microsoft's documented bulk user creation CSV format.

Employee information included names, usernames, departments and job titles.

Nine assigned-membership security groups were created:

- `EXCO-AllStaff`
- `EXCO-Management`
- `EXCO-Operations`
- `EXCO-CustomerService`
- `EXCO-Finance`
- `EXCO-HR`
- `EXCO-ITSupport`
- `EXCO-ManagementReports-Readers`
- `EXCO-ITSupport-Azure-Readers`

Employee group memberships were imported using separate CSV files.

The groups were used to organise employees and manage access to Azure resources according to their responsibilities.

For the original employee details, security group memberships and inherited Azure permissions, see the [Employee Directory & Access Register](Documentation/employee-directory.md).

## Azure Storage Configuration

An Azure Storage account was created to provide shared and departmental document storage.

Six private Blob containers were configured, representing the organisation's shared resources and individual departments.

Storage security settings included:

- Anonymous Blob access disabled.
- Secure transfer required.
- Minimum TLS version 1.2.
- Locally redundant storage.
- Microsoft Entra ID authorisation through the Azure portal.
- Public network access enabled for the training environment.

Fictional test documents were uploaded to each container to support access testing.

## Security and Access Control

Access was assigned through Microsoft Entra ID security groups rather than assigning permissions individually to employees.

The configuration used both Azure management-plane permissions and Blob data-plane permissions.

### RBAC Permissions Matrix

| Security group | Scope | Assigned role |
|---|---|---|
| EXCO-ITSupport-Azure-Readers | Resource group | Reader |
| EXCO-AllStaff | Storage account | Reader |
| EXCO-AllStaff | Shared container | Storage Blob Data Reader |
| EXCO-Operations | Operations container | Storage Blob Data Contributor |
| EXCO-CustomerService | Customer Service container | Storage Blob Data Contributor |
| EXCO-Finance | Finance container | Storage Blob Data Contributor |
| EXCO-HR | Human Resources container | Storage Blob Data Contributor |
| EXCO-ManagementReports-Readers | Management Reports container | Storage Blob Data Reader |

### Permission Differences

Azure Reader provides visibility into Azure resource configuration but does not automatically grant access to Blob data.

Storage Blob Data Reader provides read access to Blob data.

Storage Blob Data Contributor provides permissions to read, upload, modify and delete Blob data.

This separation allowed employees to access the documents required for their roles without automatically receiving access to other departments' confidential documents.

IT Support could inspect Azure resources through its Reader assignment without automatically receiving access to departmental Blob containers.

## Access Testing and Verification

Test accounts were used to verify that the configured permissions worked as intended.

Thomas Reed was used for the main storage access tests.

| Test | Result |
|---|---|
| Read Operations document | Successful |
| Download Operations document | Successful |
| Read Finance document | Access denied |
| Read Shared document | Successful |
| Upload to Operations | Successful |
| Upload to Shared | Permission denied |

The results demonstrated the difference between read-only and contributor permissions.

Grace Wilson was also tested following her promotion to Operations Supervisor.

She successfully accessed Management Reports but could not access Finance documents.

These tests helped verify that group membership and role assignments were producing the intended access restrictions.

## Helpdesk and Administration Scenarios

Several common IT administration scenarios were completed as part of the project.

### EXCO-001 – Forgotten Password

- Reset Thomas Reed's password through Microsoft Entra ID.
- Required a password change at the next sign-in.
- Verified that Thomas could successfully sign in again.

### EXCO-002 – Employee Promotion

- Updated Grace Wilson's job title from Maintenance Coordinator to Operations Supervisor.
- Kept her department as Operations.
- Added her to `EXCO-ManagementReports-Readers`.
- Tested her new access successfully.

### EXCO-003 – Employee Departure

- Disabled Ella Morgan's account.
- Revoked her existing sessions.
- Removed her group memberships.
- Retained the account rather than deleting it.
- Inspected the associated audit log activity.

### EXCO-004 – Accidental Account Deletion

- Deleted Olivia Chen's account as a recovery exercise.
- Restored the account through Deleted users.
- Verified that her employee information and group memberships were restored.

### EXCO-005 – Audit and Sign-in Investigation

- Investigated Ella Morgan's account-disable audit event.
- Examined the administrative action details and target information.
- Located Thomas Reed's successful Azure Portal sign-in.
- Reviewed the sign-in details and authentication information.
- Identified an earlier interrupted sign-in associated with password expiry.

## Evidence

Selected screenshots provide examples of the configuration, access testing and administration tasks completed during the project.

| Area | Selected evidence |
|---|---|
| Identity setup | [Bulk employee creation](Screenshots/01-bulk-user-creation.png) · [Security groups](Screenshots/03-security-groups-created.png) · [Bulk membership import](Screenshots/04-allstaff-import-success.png) |
| Azure storage and RBAC | [Storage account](Screenshots/09-storage-account-created.png) · [Departmental containers](Screenshots/10-department-storage-containers.png) · [RBAC overview](Screenshots/18-rbac-permissions-overview.png) |
| Access testing | [Finance access denied](Screenshots/21-finance-access-denied.png) · [Operations upload](Screenshots/23-operations-upload-test.png) · [Shared upload denied](Screenshots/24-shared-upload-denied.png) |
| Helpdesk tasks | [Password reset verified](Screenshots/27-helpdesk-password-reset-verified.png) · [Employee promotion](Screenshots/28-employee-job-title-updated.png) · [Account disabled](Screenshots/32-employee-account-disabled.png) · [Account restored](Screenshots/36-user-account-restored.png) |
| Audit and sign-in investigation | [Account-disable audit events](Screenshots/39-entra-audit-log-user-disable-list.png) · [Audit event details](Screenshots/40-entra-audit-log-user-disable-details.png) · [Successful sign-in](Screenshots/43-entra-successful-signin.png) |

The complete screenshot collection is available in the [`Screenshots`](Screenshots/) folder.

## Learning Outcomes

This project provided practical experience with:

- Microsoft Entra ID user administration.
- Bulk user and group membership management.
- Security group design.
- Azure RBAC and permission scopes.
- Blob Storage access management.
- Least-privilege access.
- Access testing and troubleshooting.
- Employee lifecycle administration.
- Password recovery and account restoration.
- Audit log and sign-in investigation.

The project was designed to provide hands-on practice with tasks that could form part of an entry-level IT support or Azure administration role.
