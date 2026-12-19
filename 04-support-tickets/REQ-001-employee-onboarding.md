# REQ-001 - Employee Onboarding

## Ticket Information

| Field | Details |
|---|---|
| Ticket ID | REQ-001 |
| Request Type | Service Request |
| Category | Identity and Access Management |
| Priority | P3 - Normal |
| Status | Provisioned - Pending Login Validation |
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
| Employee workstation login | Pending |

## Evidence

### Account Provisioning

![Account creation](../07-screenshots/44-create-employee-account.png)

### Departmental Access

![Group membership](../07-screenshots/47-employee-group-membership-verification.png)

### Security Validation

![Security validation](../07-screenshots/48-employee-account-security-validation.png)

### Privilege Verification

![Privilege verification](../07-screenshots/49-employee-access-privilege-verification.png)

## Resolution Summary

All three employee accounts were provisioned
successfully with appropriate departmental group
memberships and first-login password change
requirements.

## Pending Actions

Validate employee authentication and password
changes after the Windows 11 workstation joins
the domain.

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
