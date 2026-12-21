
# REQ-001 - Employee Onboarding

## Ticket Information

| Field | Details |
|---|---|
| Ticket ID | REQ-001 |
| Request Type | Service Request |
| Category | Identity and Access Management |
| Priority | P3 - Normal |
| Status | Closed |
| Assigned To | IT Support |
| Environment | Enterprise Home Lab |
| Resolution | Employee provisioning and authentication validation completed |

## Request Description

Provision Active Directory accounts for three new
employees joining the IT, HR and Finance departments.

Each employee requires a standard domain account
and appropriate departmental security group membership.

The onboarding process also requires verification of
domain authentication, mandatory first-login password
changes and standard user access restrictions.

## Requested Accounts

| Employee | Department | Username | Security Group |
|---|---|---|---|
| James Miller | IT | james.miller | SG-IT |
| Sarah Wilson | HR | sarah.wilson | SG-HR |
| Michael Brown | Finance | michael.brown | SG-Finance |

All employee identities are fictional and created
for educational purposes.

## Environment

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Server Operating System | Windows Server 2022 |
| Employee Workstation | PC01 |
| Workstation Operating System | Windows 11 Enterprise Evaluation |
| Active Directory Domain | corp.example.test |
| NetBIOS Name | CORP |
| Domain Controller IP | 192.168.50.10 |
| Workstation IP | 192.168.50.20 |
| Administration Tools | ADUC and PowerShell |

## Actions Taken

### Account Provisioning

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

### Workstation Preparation

1. Deployed Windows 11 Enterprise on PC01.
2. Configured workstation network settings.
3. Verified domain controller connectivity.
4. Joined PC01 to the Active Directory domain.
5. Verified domain membership and secure channel.
6. Moved PC01 into the CORP Computers organisational unit.

### Employee Authentication

1. Signed in using James Miller's domain account.
2. Completed IT employee authentication testing.
3. Signed in using Sarah Wilson's domain account.
4. Completed HR employee authentication testing.
5. Signed in using Michael Brown's domain account.
6. Completed Finance employee authentication testing.
7. Completed mandatory first-login password changes.
8. Verified employee identities and departmental
   security group memberships.
9. Verified standard user privileges.
10. Tested administrative access restrictions.

## Security Considerations

- Applied least-privilege principles.
- Used standard domain user accounts.
- Assigned access through security groups.
- Avoided granting unnecessary administrator privileges.
- Protected temporary password information.
- Enforced mandatory first-login password changes.
- Maintained separation between employee and
  administrator accounts.
- Verified employee security token memberships.
- Verified administrative access restrictions.
- Verified UAC administrator credential requirements
  using the IT employee account.
- Excluded passwords and sensitive credentials
  from technical documentation.

## Employee Authentication and Access Validation

The Windows 11 workstation PC01 was successfully
joined to the corp.example.test domain.

All three employees completed the planned domain
authentication and standard user access tests.

### Identity and Domain Verification

The following commands were used for workstation
and employee identity verification:

```powershell
hostname
whoami
$env:USERDOMAIN
$env:LOGONSERVER
```

### Authentication Results

| Employee | Domain Identity | Workstation | Domain | Status |
|---|---|---|---|---|
| James Miller | CORP\james.miller | PC01 | CORP | Passed |
| Sarah Wilson | CORP\sarah.wilson | PC01 | CORP | Passed |
| Michael Brown | CORP\michael.brown | PC01 | CORP | Passed |

DC01 was identified as the logon server during
the employee authentication validation process.

### Departmental Security Group Verification

The following command was used to inspect
employee security token memberships:

```powershell
whoami /groups
```

| Employee | Expected Departmental Group | Result |
|---|---|---|
| James Miller | CORP\SG-IT | Passed |
| Sarah Wilson | CORP\SG-HR | Passed |
| Michael Brown | CORP\SG-Finance | Passed |

The employee security tokens were checked for
appropriate departmental security group memberships
and unexpected privileged group memberships.

The tested employee accounts operated with
standard user privileges.

### Administrative Privilege Verification

The following PowerShell command was used to
verify whether the current employee session
possessed active administrator privileges:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

Expected result:

```text
False
```

### Administrative Privilege Results

| Employee | Administrator Privileges | Result |
|---|---|---|
| James Miller | False | Passed |
| Sarah Wilson | False | Passed |
| Michael Brown | False | Passed |

The results confirmed that the tested employee
sessions did not possess active administrator
privileges.

### Restricted Administrative Access

The following command was executed from each
standard employee session:

```powershell
net session
```

Expected and observed result:

```text
System error 5 has occurred.

Access is denied.
```

| Employee | Administrative Command Result | Validation |
|---|---|---|
| James Miller | Access denied | Passed |
| Sarah Wilson | Access denied | Passed |
| Michael Brown | Access denied | Passed |

The administrative operation was denied as expected
for each employee account.

These results demonstrate least-privilege enforcement
for the tested administrative operation.

### User Account Control Verification

An attempt was made to launch Windows PowerShell
with administrative privileges while signed in
as James Miller.

Windows User Account Control displayed a credential
prompt requiring an authorised administrator
username and password.

The elevation request was cancelled without
providing administrator credentials.

This confirmed that the tested IT employee account
could not elevate privileges without authorised
administrator credentials.

## Validation

### Account Provisioning Validation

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
| Workstation secure channel | Passed |

### Employee Authentication Validation

| Validation Check | IT | HR | Finance |
|---|---|---|---|
| Account provisioning | Passed | Passed | Passed |
| First-login password change | Passed | Passed | Passed |
| Domain authentication | Passed | Passed | Passed |
| Employee identity verification | Passed | Passed | Passed |
| Departmental security group verification | Passed | Passed | Passed |
| Standard user privilege verification | Passed | Passed | Passed |
| Administrative access restriction | Passed | Passed | Passed |

### Additional Security Validation

| Validation Check | Result |
|---|---|
| IT employee UAC administrator credential requirement | Passed |
| Administrative privilege check | False for all tested employees |
| Unauthorised administrative command | Access denied as expected |
| Departmental shared folder permissions | Outside current request scope |

### Overall Validation Summary

| Metric | Result |
|---|---|
| Employees requested | 3 |
| Employees provisioned | 3 |
| Employee authentication completed | 3 |
| Departmental group verification completed | 3 |
| Least-privilege testing completed | 3 |
| Outstanding onboarding actions | 0 |
| Service request status | Closed |

## Evidence

### Account Provisioning

![Account creation](../07-screenshots/44-create-employee-account.png)

### Departmental Group Membership

![Group membership](../07-screenshots/47-employee-group-membership-verification.png)

### Account Security Validation

![Security validation](../07-screenshots/48-employee-account-security-validation.png)

### Account Privilege Verification

![Privilege verification](../07-screenshots/49-employee-access-privilege-verification.png)

### IT Employee - James Miller

#### First-Login Password Change

![IT first-login password change](../07-screenshots/72-employee-first-login-password-change.png)

#### Domain Authentication

![IT domain login verification](../07-screenshots/73-employee-domain-login-verification.png)

#### Security Group Verification

![IT security group verification](../07-screenshots/74-employee-security-group-verification.png)

#### Administrative Privilege Verification

![IT administrator privilege verification](../07-screenshots/75-employee-admin-privilege-verification.png)

#### Restricted Administrative Access

![IT access denied verification](../07-screenshots/76-employee-access-denied-verification.png)

#### User Account Control Verification

![IT UAC credential prompt](../07-screenshots/77-employee-uac-credential-prompt.png)

### HR Employee - Sarah Wilson

#### First-Login Password Change

![HR first-login password change](../07-screenshots/79-hr-employee-first-login-password-change.png)

#### Domain Authentication

![HR domain login verification](../07-screenshots/80-hr-employee-domain-login-verification.webp)

#### Security Group Verification

![HR security group verification](../07-screenshots/81-hr-employee-security-group-verification.webp)

#### Least-Privilege Verification

![HR least-privilege verification](../07-screenshots/82-hr-employee-least-privilege-verification.webp)

### Finance Employee - Michael Brown

#### First-Login Password Change

![Finance first-login password change](../07-screenshots/83-finance-employee-first-login-password-change.png)

#### Domain Authentication

![Finance domain login verification](../07-screenshots/84-finance-employee-domain-login-verification.webp)

#### Security Group Verification

![Finance security group verification](../07-screenshots/85-finance-employee-security-group-verification.webp)

#### Least-Privilege Verification

![Finance least-privilege verification](../07-screenshots/86-finance-employee-least-privilege-verification.webp)

## PowerShell and Diagnostic Commands

| Command | Purpose |
|---|---|
| New-ADUser | Employee account provisioning |
| Set-ADUser | Employee account configuration |
| Get-ADUser | Employee account verification |
| New-ADGroup | Departmental security group creation |
| Add-ADGroupMember | Security group membership assignment |
| Get-ADGroupMember | Security group membership verification |
| Get-ADPrincipalGroupMembership | Employee group membership inspection |
| Read-Host -AsSecureString | Secure password input |
| hostname | Workstation identity verification |
| whoami | Employee identity verification |
| whoami /groups | Employee security token inspection |
| $env:USERDOMAIN | Domain identity verification |
| $env:LOGONSERVER | Logon server identification |
| WindowsPrincipal.IsInRole | Administrative privilege verification |
| net session | Administrative access restriction testing |

## Resolution Summary

All three employee accounts were provisioned
successfully with appropriate departmental
organisational units, security group memberships
and first-login password change requirements.

The Windows 11 workstation PC01 was successfully
joined to the Active Directory domain and prepared
for employee authentication.

James Miller, Sarah Wilson and Michael Brown
completed the planned employee authentication
and least-privilege validation tests.

The employee accounts were verified as standard
domain users with the appropriate departmental
security group memberships.

Administrative privilege checks returned False,
and attempts to execute the tested administrative
command returned System Error 5 - Access is denied.

User Account Control credential protection was
also verified using the IT employee account.

All requested employee accounts have been
provisioned and validated.

The service request is considered resolved
and closed.

## Closure Checklist

- [x] Provision all requested employee accounts.
- [x] Assign appropriate departmental organisational units.
- [x] Configure employee department attributes.
- [x] Assign departmental security group memberships.
- [x] Configure temporary passwords.
- [x] Configure mandatory first-login password changes.
- [x] Verify employee account enabled status.
- [x] Verify employee account security.
- [x] Prepare domain-joined employee workstation.
- [x] Validate IT employee authentication.
- [x] Validate HR employee authentication.
- [x] Validate Finance employee authentication.
- [x] Complete first-login password change validation.
- [x] Verify departmental security group memberships.
- [x] Verify standard user privileges.
- [x] Verify administrative access restrictions.
- [x] Complete service request resolution.

## Pending Actions

None within the scope of this service request.

Departmental shared folder access, SMB permissions,
NTFS permissions and Group Policy configuration
will be implemented and validated separately
during subsequent project phases.

## Lessons Learned

- Employee onboarding requires both account creation
  and post-provisioning authentication validation.

- Active Directory security groups provide a
  structured foundation for departmental access
  management.

- Directory group membership and workstation
  security token membership should both be verified.

- Mandatory first-login password changes help
  protect temporary account credentials.

- Successful domain authentication does not
  automatically confirm appropriate access privileges.

- Administrative privilege checks and restricted
  command execution provide practical evidence
  of least-privilege enforcement.

- An access denied result can represent a
  successful security validation when the
  operation is intentionally restricted.

- Departmental security group membership alone
  does not enforce file access restrictions until
  resource permissions are configured.

- Technical documentation should distinguish
  completed validation from planned configuration.

## Skills Demonstrated

- Service request management
- Active Directory user administration
- Active Directory Users and Computers
- Employee onboarding
- Identity and access management
- Organisational unit management
- Security group administration
- Employee account security configuration
- Domain authentication
- Windows workstation administration
- PowerShell administration
- Security token inspection
- Least-privilege validation
- Administrative access restriction testing
- User Account Control verification
- Post-provisioning validation
- Technical troubleshooting
- Evidence collection
- Technical documentation
- Service request closure

## Related Documentation

- [Lab Environment](../01-lab-setup/environment.md)
- [Active Directory Administration](../02-active-directory/README.md)
- [INC-006 - Workstation Domain Join Issue](INC-006-workstation-domain-join-issue.md)
- [Main Project README](../README.md)

## Disclaimer

This service request is a simulated enterprise
IT support scenario using fictional employees.

All account provisioning, authentication testing
and security validation activities were conducted
within a personal virtual lab environment.

The project demonstrates practical home lab
experience rather than production enterprise
administration experience.
