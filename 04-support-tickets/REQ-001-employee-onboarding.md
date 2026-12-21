# REQ-001 - Employee Onboarding

## Ticket Information

| Field | Details |
|---|---|
| Ticket ID | REQ-001 |
| Request Type | Service Request |
| Category | Identity and Access Management |
| Priority | P3 - Normal |
| Status | Provisioned - IT User Login Validated |
| Assigned To | IT Support |
| Environment | Enterprise Home Lab |

## Request Description

Provision Active Directory accounts for three new
employees joining the IT, HR and Finance departments.

Each employee requires a standard domain account
and appropriate departmental security group membership.

## Requested Accounts

| Employee | Department | Username |
|---|---|---|
| James Miller | IT | james.miller |
| Sarah Wilson | HR | sarah.wilson |
| Michael Brown | Finance | michael.brown |

## Actions Taken

1. Verified Active Directory availability.
2. Created departmental organisational units.
3. Created global security groups.
4. Provisioned employee accounts using ADUC
   and PowerShell.
5. Configured temporary passwords.
6. Enabled mandatory password changes at first login.
7. Assigned departmental security group memberships.
8. Verified account status and department attributes.
9. Checked for unexpected privileged group memberships.

## Security Considerations

- Applied least-privilege principles.
- Used standard domain user accounts.
- Assigned access through security groups.
- Avoided granting unnecessary administrator privileges.
- Protected temporary password information.

## Validation

| Validation Check | Result |
|---|---|
| Employee accounts created | Passed |
| Correct departmental OUs | Passed |
| Accounts enabled | Passed |
| Correct department attributes | Passed |
| Security group membership | Passed |
| Mandatory password change configured | Passed |
| No unexpected privileged group memberships | Passed |
| Workstation domain membership | Passed |
| James Miller domain authentication | Passed |
| IT security group membership on PC01 | Passed |
| Standard user privilege verification | Passed |
| UAC administrator credential requirement | Passed |
| Unauthorised administrative command | Access denied as expected |
| HR employee authentication | Pending |
| Finance employee authentication | Pending |

## Evidence

### Account Provisioning

![Account creation](../07-screenshots/44-create-employee-account.png)

### Departmental Access

![Group membership](../07-screenshots/47-employee-group-membership-verification.png)

### Security Validation

![Security validation](../07-screenshots/48-employee-account-security-validation.png)

### Privilege Verification

![Privilege verification](../07-screenshots/49-employee-access-privilege-verification.png)


### First-Login Password Change

![First-login password change](../07-screenshots/72-employee-first-login-password-change.png)

### Employee Domain Authentication

![Domain login verification](../07-screenshots/73-employee-domain-login-verification.png)

### Employee Security Group Verification

![Security group verification](../07-screenshots/74-employee-security-group-verification.png)

### Administrative Privilege Verification

![Administrator privilege verification](../07-screenshots/75-employee-admin-privilege-verification.png)

### Restricted Administrative Access

![Access denied verification](../07-screenshots/76-employee-access-denied-verification.png)

### User Account Control Verification

![UAC credential prompt](../07-screenshots/77-employee-uac-credential-prompt.png)


## Employee Authentication and Access Validation

The Windows 11 workstation PC01 was successfully
joined to the corp.example.test domain.

James Miller authenticated using his domain account.

The following commands were used to verify identity,
security group membership and administrative privileges:

- whoami
- whoami /groups
- net session

The employee was confirmed as a member of CORP\SG-IT.

Administrative privilege verification returned False.

Attempting to execute an administrative command
returned System Error 5 - Access is denied.

Windows User Account Control also required
administrator credentials when requesting elevation.

These results demonstrate successful domain
authentication and least-privilege enforcement
for the tested employee account.

## Resolution Summary

All three employee accounts were provisioned
successfully with appropriate departmental group
memberships and first-login password change
requirements.

## Pending Actions

- Validate Sarah Wilson's domain authentication.
- Validate Michael Brown's domain authentication.
- Confirm first-login password changes for all employees.

## Skills Demonstrated

- Service request management
- Active Directory user administration
- Employee onboarding
- Access management
- PowerShell
- Security validation
- Technical documentation

## Disclaimer

This service request is a simulated enterprise
IT support scenario using fictional employees.
