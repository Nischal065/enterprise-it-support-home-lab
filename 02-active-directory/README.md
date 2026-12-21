
# Active Directory Administration

## Objective

Implement a structured Active Directory environment
to simulate enterprise identity management, employee
provisioning, workstation domain integration and
role-based access control.

## Environment

| Component | Configuration |
|---|---|
| Server | DC01 |
| Server Operating System | Windows Server 2022 |
| Workstation | PC01 |
| Workstation Operating System | Windows 11 Enterprise Evaluation |
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Server IP | 192.168.50.10 |
| Workstation IP | 192.168.50.20 |
| DNS Server | 192.168.50.10 |
| Administration Tools | ADUC and PowerShell |
| Network | VMnet2 - Host-only |

## Organisational Unit Structure

```text
corp.example.test
└── CORP
    ├── Computers
    │   └── PC01
    ├── Groups
    │   ├── SG-IT
    │   ├── SG-HR
    │   └── SG-Finance
    └── Users
        ├── Finance
        │   └── Michael Brown
        ├── HR
        │   └── Sarah Wilson
        └── IT
            └── James Miller
```

Custom organisational units were created to separate
employee accounts, security groups and workstations
from default Active Directory containers.

Accidental deletion protection was configured during
OU creation.

Following successful domain integration, PC01 was
moved from the default Computers container into
the custom CORP Computers organisational unit.

This structure supports centralised administration
and future Group Policy configuration.

## Departmental Security Groups

| Group | Scope | Category |
|---|---|---|
| SG-IT | Global | Security |
| SG-HR | Global | Security |
| SG-Finance | Global | Security |

Security groups were created using both graphical
administration tools and PowerShell.

Departmental groups provide the foundation for
role-based access control, shared folder permissions
and centralised resource access management.

Departmental group memberships have been verified
during employee provisioning and workstation
authentication testing.

Resource permissions will be configured separately
during the file services phase.

## Employee Provisioning

| Employee | Username | Department | Group |
|---|---|---|---|
| James Miller | james.miller | IT | SG-IT |
| Sarah Wilson | sarah.wilson | HR | SG-HR |
| Michael Brown | michael.brown | Finance | SG-Finance |

All accounts are fictional and created for lab purposes.

Each employee account was provisioned with:

- A standard domain user account.
- Appropriate departmental organisational unit.
- Correct department attributes.
- Departmental security group membership.
- A temporary password.
- Mandatory password change at first login.
- No unnecessary administrative privileges.

### Employee Provisioning Status

| Employee | Account Provisioning | First-Login Password Change | Authentication |
|---|---|---|---|
| James Miller | Completed | Completed | Passed |
| Sarah Wilson | Completed | Completed | Passed |
| Michael Brown | Completed | Completed | Passed |

All three employees completed the planned
onboarding and workstation authentication tests.

## Workstation Domain Integration

The Windows 11 Enterprise workstation was deployed
and configured to communicate with the Active
Directory domain controller.

### Workstation Configuration

| Component | Configuration |
|---|---|
| Hostname | PC01 |
| IPv4 Address | 192.168.50.20 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.50.10 |
| Domain | corp.example.test |
| Domain Controller | DC01 |
| Domain Membership | Joined |
| Secure Channel | Healthy |
| Organisational Unit | CORP/Computers |

### Pre-Domain Join Validation

Before joining the domain, the following checks
were completed:

- Workstation network configuration.
- Connectivity to the domain controller.
- DNS forward resolution.
- LDAP SRV record resolution.
- TCP connectivity to LDAP port 389.

### Domain Join Operation

The workstation was joined to the domain using
PowerShell and domain administrator credentials.

```powershell
$cred = Get-Credential -UserName "CORP\Administrator" -Message "Enter domain administrator credentials"

Add-Computer -DomainName "corp.example.test" -Credential $cred -Verbose

Restart-Computer
```

An authentication error occurred during the
initial domain join attempt.

The issue was resolved by retrying the operation
on PC01 using explicitly specified domain
administrator credentials.

The exact cause of the initial credential
rejection was not conclusively established.

See [INC-006](../04-support-tickets/INC-006-workstation-domain-join-issue.md)
for detailed troubleshooting.

### Domain Membership Verification

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

Expected and observed domain membership:

| Property | Result |
|---|---|
| Name | PC01 |
| Domain | corp.example.test |
| PartOfDomain | True |

### Secure Channel Verification

```powershell
Test-ComputerSecureChannel -Verbose
```

Result:

```text
True
```

The result confirmed that PC01 maintained a
healthy trust relationship with the domain.

### Domain Controller Discovery

```powershell
nltest /dsgetdc:corp.example.test
```

The workstation successfully discovered DC01
at IP address 192.168.50.10.

## Computer Object Management

After successfully joining the domain, PC01 was
moved from the default Computers container into
the custom Computers organisational unit.

The following PowerShell command was used
to verify computer object placement on DC01.

```powershell
Get-ADComputer -Identity "PC01" |
Select-Object Name, DistinguishedName
```

Computer distinguished name:

```text
CN=PC01,OU=Computers,OU=CORP,DC=corp,DC=example,DC=test
```

Placing workstations into dedicated organisational
units supports centralised computer administration
and targeted Group Policy deployment.

## Employee Authentication

James Miller, Sarah Wilson and Michael Brown
successfully completed domain authentication
testing on PC01 using their respective Active
Directory accounts.

### Authentication Configuration

| Employee | Department | Domain Username | Security Group |
|---|---|---|---|
| James Miller | IT | CORP\james.miller | CORP\SG-IT |
| Sarah Wilson | HR | CORP\sarah.wilson | CORP\SG-HR |
| Michael Brown | Finance | CORP\michael.brown | CORP\SG-Finance |

All three employees use standard domain accounts.

### First-Login Password Change

Each employee account was configured to require
a password change during the initial domain login.

The employees completed the first-login password
change process before continuing with workstation
authentication and access validation.

Temporary and updated passwords are excluded
from all public documentation.

### Identity Verification

The following commands were used during
employee authentication testing:

```powershell
hostname
whoami
$env:USERDOMAIN
$env:LOGONSERVER
```

These commands verify the workstation identity,
current employee identity, domain and logon server.

### Employee Identity Results

| Employee | Domain Identity | Authentication |
|---|---|---|
| James Miller | corp\james.miller | Passed |
| Sarah Wilson | corp\sarah.wilson | Passed |
| Michael Brown | corp\michael.brown | Passed |

Expected workstation and domain information:

| Property | Expected Result |
|---|---|
| Hostname | PC01 |
| User Domain | CORP |
| Logon Server | DC01 |

### Security Group Verification

```powershell
whoami /groups
```

The employee security tokens were inspected to
verify departmental security group memberships
and identify unexpected privileged groups.

### Departmental Security Token Results

| Employee | SG-IT | SG-HR | SG-Finance |
|---|---|---|---|
| James Miller | Present | Absent | Absent |
| Sarah Wilson | Absent | Present | Absent |
| Michael Brown | Absent | Absent | Present |

The employees were assigned to their respective
departmental security groups without unnecessary
cross-departmental group memberships.

### Standard User Security Token

The employee security token validation included
inspection of standard Windows security groups
and integrity levels.

Expected standard user characteristics:

- BUILTIN\Users membership.
- Authenticated Users membership.
- Appropriate departmental security group membership.
- No unexpected BUILTIN\Administrators membership.
- Medium Mandatory Level.

### Employee Authentication Status

| Employee | Department | Account Provisioning | Workstation Authentication |
|---|---|---|---|
| James Miller | IT | Completed | Passed |
| Sarah Wilson | HR | Completed | Passed |
| Michael Brown | Finance | Completed | Passed |

## Least-Privilege Access Validation

Administrative access restrictions were tested
while signed in as each employee on PC01.

The objective was to verify that standard
employee sessions could not perform the tested
administrative operations.

### Administrative Privilege Verification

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

An administrative command was executed from
each standard employee session.

```powershell
net session
```

Expected and observed result:

```text
System error 5 has occurred.

Access is denied.
```

### Administrative Access Restriction Results

| Employee | Command Result | Validation |
|---|---|---|
| James Miller | Access denied | Passed |
| Sarah Wilson | Access denied | Passed |
| Michael Brown | Access denied | Passed |

The command was denied as expected because
the employee sessions did not possess the
required administrative privileges.

### User Account Control Verification

An attempt was made to launch Windows PowerShell
with administrative privileges while signed in
as James Miller.

Windows User Account Control displayed a credential
prompt requiring an authorised administrator
username and password.

The elevation request was cancelled without
providing administrator credentials.

This confirmed that the tested IT employee
account could not elevate privileges without
authorised administrator credentials.

### Access Control Validation Results

| Security Test | IT | HR | Finance |
|---|---|---|---|
| Domain authentication | Passed | Passed | Passed |
| First-login password change | Passed | Passed | Passed |
| Departmental group membership | Passed | Passed | Passed |
| Administrator privilege check | Passed | Passed | Passed |
| Restricted administrative command | Passed | Passed | Passed |

UAC administrator credential protection was
additionally verified using the IT employee
account.

These results demonstrate least-privilege
enforcement for the tested employee sessions.

Departmental file and folder access restrictions
have not yet been implemented or validated.

## Security Controls

- Standard domain user accounts.
- Department-based security group membership.
- Unique temporary passwords.
- Mandatory password change at first login.
- Completed first-login password change validation.
- No unexpected privileged group memberships observed.
- Separation of users, groups and computers.
- Accidental deletion protection for organisational units.
- Secure administrator credential handling.
- Workstation domain trust verification.
- Standard employee privilege enforcement.
- Restricted administrative command execution.
- UAC administrator credential protection.
- Employee security token inspection.
- Separation of employee and administrator accounts.
- Private and isolated virtual network.
- Exclusion of passwords from public documentation.

## PowerShell Commands Used

### Organisational Unit Management

- New-ADOrganizationalUnit
- Get-ADOrganizationalUnit

### Security Group Management

- New-ADGroup
- Set-ADGroup
- Get-ADGroup
- Add-ADGroupMember
- Get-ADGroupMember
- Get-ADPrincipalGroupMembership

### Employee Account Management

- New-ADUser
- Set-ADUser
- Get-ADUser
- Read-Host -AsSecureString

### Workstation Domain Management

- Get-Credential
- Add-Computer
- Restart-Computer
- Get-ADComputer
- Get-CimInstance
- Test-ComputerSecureChannel
- Test-NetConnection

### Windows Diagnostic Commands

| Command | Purpose |
|---|---|
| hostname | Workstation identity verification |
| ipconfig | Network configuration inspection |
| ping | Network connectivity testing |
| nslookup | DNS resolution testing |
| nltest | Domain controller discovery |
| whoami | Employee identity verification |
| whoami /groups | Security token inspection |
| $env:USERDOMAIN | Domain identity verification |
| $env:LOGONSERVER | Logon server identification |
| WindowsPrincipal.IsInRole | Administrator privilege verification |
| net session | Administrative access restriction testing |

## Validation Results

### Active Directory and Identity Management

| Test | Result |
|---|---|
| OU structure | Passed |
| Departmental security groups | Passed |
| Employee account creation | Passed |
| Department attributes | Passed |
| Account enabled status | Passed |
| Group membership | Passed |
| Password change configuration | Passed |
| Group membership privilege check | Passed |

### Workstation Domain Integration

| Test | Result |
|---|---|
| Workstation network connectivity | Passed |
| DNS resolution | Passed |
| LDAP SRV record verification | Passed |
| LDAP port connectivity | Passed |
| Workstation domain join | Passed |
| Domain membership verification | Passed |
| Secure channel verification | Passed |
| Domain controller discovery | Passed |
| Computer OU placement | Passed |

### Employee Authentication and Security

| Test | Result |
|---|---|
| IT employee authentication | Passed |
| HR employee authentication | Passed |
| Finance employee authentication | Passed |
| IT employee security group verification | Passed |
| HR employee security group verification | Passed |
| Finance employee security group verification | Passed |
| First-login password change validation | Completed |
| IT standard user privilege verification | Passed |
| HR standard user privilege verification | Passed |
| Finance standard user privilege verification | Passed |
| Administrative access restriction | Passed for all three employees |
| IT employee UAC credential protection | Passed |
| Employee onboarding service request | Closed |

### Overall Validation Summary

| Metric | Result |
|---|---|
| Employee accounts provisioned | 3 of 3 |
| Employee authentication completed | 3 of 3 |
| Departmental group verification completed | 3 of 3 |
| Least-privilege testing completed | 3 of 3 |
| Outstanding onboarding actions | None |
| REQ-001 status | Closed |
| Departmental resource access | Planned |
| Group Policy configuration | Planned |

## Evidence

### Organisational Unit Structure

![OU structure](../07-screenshots/40-active-directory-ou-structure.png)

### Departmental Security Groups

![Security groups](../07-screenshots/43-departmental-security-groups.png)

### Employee Account Verification

![Employee accounts](../07-screenshots/46-employee-accounts-verification.png)

### Group Membership Verification

![Group membership](../07-screenshots/47-employee-group-membership-verification.png)

### Account Security Validation

![Security validation](../07-screenshots/48-employee-account-security-validation.png)

### Access Privilege Verification

![Privilege verification](../07-screenshots/49-employee-access-privilege-verification.png)

### Successful Workstation Domain Join

![Domain join success](../07-screenshots/67-pc01-domain-join-success.png)

### Domain Membership Verification

![Domain membership verification](../07-screenshots/68-pc01-domain-membership-verification.png)

### Computer Organisational Unit Placement

![Computer OU verification](../07-screenshots/71-pc01-computer-ou-aduc.png)

### IT Employee - James Miller

#### First-Login Password Change

![IT first-login password change](../07-screenshots/72-employee-first-login-password-change.png)

#### Employee Domain Authentication

![IT domain login verification](../07-screenshots/73-employee-domain-login-verification.png)

#### Employee Security Group Verification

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

#### Employee Domain Authentication

![HR domain login verification](../07-screenshots/80-hr-employee-domain-login-verification.webp)

#### Employee Security Group Verification

![HR security group verification](../07-screenshots/81-hr-employee-security-group-verification.webp)

#### Least-Privilege Verification

![HR least-privilege verification](../07-screenshots/82-hr-employee-least-privilege-verification.webp)

### Finance Employee - Michael Brown

#### First-Login Password Change

![Finance first-login password change](../07-screenshots/83-finance-employee-first-login-password-change.png)

#### Employee Domain Authentication

![Finance domain login verification](../07-screenshots/84-finance-employee-domain-login-verification.webp)

#### Employee Security Group Verification

![Finance security group verification](../07-screenshots/85-finance-employee-security-group-verification.webp)

#### Least-Privilege Verification

![Finance least-privilege verification](../07-screenshots/86-finance-employee-least-privilege-verification.webp)

## Recovery Snapshots

| Virtual Machine | Snapshot | Purpose |
|---|---|---|
| DC01 | DC01-AD-DNS-Baseline | Validated Active Directory and DNS configuration |
| DC01 | DC01-AD-User-Provisioning-Complete | Completed employee provisioning |
| PC01 | PC01-Domain-Joined-Baseline | Validated workstation domain integration |
| PC01 | PC01-Employee-Authentication-Complete | Completed employee authentication and least-privilege validation |

Snapshots provide recovery points before implementing
additional Active Directory configurations, shared
folder permissions and Group Policy settings.

Snapshots are lab recovery mechanisms and do not
replace independent system backups.

### Workstation Baseline Snapshot

![Workstation baseline snapshot](../07-screenshots/78-pc01-domain-joined-baseline-snapshot.png)

### Employee Authentication Baseline Snapshot

![Employee authentication baseline snapshot](../07-screenshots/87-pc01-employee-authentication-complete-snapshot.png)

The employee authentication baseline includes:

- Validated workstation domain membership.
- Healthy domain secure channel.
- Computer organisational unit placement.
- IT employee authentication.
- HR employee authentication.
- Finance employee authentication.
- First-login password change validation.
- Departmental security group verification.
- Standard employee privilege verification.
- Administrative access restriction testing.

This baseline provides a workstation recovery
point before implementing departmental file
services and Group Policy configurations.

## Related Support Tickets

| Ticket | Description | Status |
|---|---|---|
| [REQ-001](../04-support-tickets/REQ-001-employee-onboarding.md) | Employee onboarding | Closed |
| [INC-006](../04-support-tickets/INC-006-workstation-domain-join-issue.md) | Workstation domain join issue | Resolved |

REQ-001 represents a simulated employee onboarding
service request.

All three employee accounts were provisioned
and completed the planned authentication and
least-privilege validation tests.

INC-006 represents an actual technical issue
encountered during the configuration of the lab.

## Lessons Learned

- Organisational units provide a structured approach
  to managing employee accounts, security groups
  and computer objects.

- Active Directory security groups provide the
  foundation for group-based resource permissions.

- Employee account creation should be followed by
  workstation authentication validation.

- Security group membership should be verified
  within the employee's active security token.

- Successful domain authentication does not
  automatically confirm appropriate access privileges.

- Administrative privilege checks help validate
  standard employee access restrictions.

- Access denied can represent a successful
  security test when an operation is intentionally
  restricted.

- Mandatory first-login password changes help
  protect temporary credentials.

- Departmental security group membership alone
  does not enforce resource access restrictions.

- SMB and NTFS permissions must be configured
  separately to enforce departmental file access.

- Recovery snapshots provide controlled lab
  recovery points before major configuration changes.

## Skills Demonstrated

- Active Directory administration.
- Identity and access management.
- Employee account provisioning.
- Organisational unit management.
- Security group administration.
- Windows workstation deployment.
- Active Directory domain integration.
- Domain join troubleshooting.
- Authentication troubleshooting.
- Computer object management.
- Domain trust relationship verification.
- PowerShell administration.
- Role-based access management.
- Employee domain authentication.
- First-login password change validation.
- Employee security token inspection.
- Principle of least privilege.
- Administrative access validation.
- Restricted administrative command testing.
- User Account Control verification.
- Incident management.
- Service request management.
- Employee onboarding and service request closure.
- Virtual machine snapshot management.
- Technical documentation.
- Post-configuration validation.

## Current Progress

### Active Directory Administration

- [x] Create custom organisational units.
- [x] Configure accidental deletion protection.
- [x] Create departmental security groups.
- [x] Provision fictional employee accounts.
- [x] Assign departmental security group memberships.
- [x] Configure mandatory first-login password changes.
- [x] Validate employee account security.

### Workstation Domain Integration

- [x] Deploy Windows 11 Enterprise.
- [x] Configure workstation network settings.
- [x] Validate domain controller connectivity.
- [x] Join PC01 to the Active Directory domain.
- [x] Troubleshoot domain join authentication error.
- [x] Verify domain membership.
- [x] Verify secure channel.
- [x] Verify domain controller discovery.
- [x] Move PC01 into the Computers OU.

### Employee Access Validation

- [x] Validate IT employee authentication.
- [x] Verify IT employee security group membership.
- [x] Verify IT standard user privileges.
- [x] Verify IT restricted administrative access.
- [x] Verify IT UAC credential protection.
- [x] Create workstation baseline snapshot.
- [x] Validate HR employee authentication.
- [x] Verify HR employee security group membership.
- [x] Verify HR standard user privileges.
- [x] Verify HR restricted administrative access.
- [x] Validate Finance employee authentication.
- [x] Verify Finance employee security group membership.
- [x] Verify Finance standard user privileges.
- [x] Verify Finance restricted administrative access.
- [x] Complete first-login password change validation.
- [x] Complete employee onboarding service request.
- [x] Close REQ-001.
- [x] Create employee authentication baseline snapshot.

### File Services and Access Management

- [ ] Configure departmental shared folders.
- [ ] Configure SMB file sharing.
- [ ] Configure SMB share permissions.
- [ ] Configure NTFS permissions.
- [ ] Assign permissions using departmental security groups.
- [ ] Validate authorised departmental access.
- [ ] Validate unauthorised departmental access restrictions.
- [ ] Configure network drive mapping.
- [ ] Simulate shared folder access troubleshooting.
- [ ] Create file services baseline snapshot.

### Advanced Identity and Access Management

- [ ] Configure Group Policy Objects.
- [ ] Validate user-based Group Policy settings.
- [ ] Validate computer-based Group Policy settings.
- [ ] Simulate employee password reset.
- [ ] Simulate account lockout and unlocking.
- [ ] Simulate employee offboarding.

## Next Step

Employee provisioning, workstation domain
integration and employee authentication
validation have been completed.

The next practical milestone is Phase 5 -
File Services and Access Management.

Departmental shared folders will be configured
on DC01 using SMB and NTFS permissions.

Access permissions will be assigned through
Active Directory departmental security groups.

### Planned Departmental Access Model

| Employee | IT Folder | HR Folder | Finance Folder |
|---|---|---|---|
| James Miller | Allowed | Denied | Denied |
| Sarah Wilson | Denied | Allowed | Denied |
| Michael Brown | Denied | Denied | Allowed |

This table represents the intended access model.

The departmental file permissions have not
yet been implemented or validated.

### Planned Validation Activities

1. Create departmental folders on DC01.
2. Configure SMB file shares.
3. Configure share permissions.
4. Configure NTFS permissions.
5. Assign departmental security group permissions.
6. Verify authorised employee access.
7. Verify unauthorised employee access restrictions.
8. Configure network drive mapping.
9. Troubleshoot simulated shared folder access issues.
10. Document configuration and validation results.
11. Create a file services baseline snapshot.

Following file services configuration, the project
will progress to Group Policy administration,
employee account lifecycle management and
additional IT support scenarios.

## Related Documentation

- [Main Project README](../README.md)
- [Lab Environment](../01-lab-setup/environment.md)
- [REQ-001 - Employee Onboarding](../04-support-tickets/REQ-001-employee-onboarding.md)
- [INC-006 - Workstation Domain Join Issue](../04-support-tickets/INC-006-workstation-domain-join-issue.md)
- [Technical Screenshots](../07-screenshots/)

## Disclaimer

This Active Directory environment is part of a
personal enterprise IT support home lab.

All employee accounts and departmental identities
are fictional.

The environment is isolated from production
infrastructure and is intended for practical
learning and technical skills development.

This project demonstrates practical home lab
experience rather than production enterprise
administration experience.
