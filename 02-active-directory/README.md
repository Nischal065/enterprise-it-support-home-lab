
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

See INC-006 for detailed troubleshooting.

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

James Miller successfully authenticated on PC01
using his Active Directory domain account.

### Authentication Configuration

| Component | Details |
|---|---|
| Employee | James Miller |
| Department | IT |
| Domain Username | CORP\james.miller |
| Workstation | PC01 |
| Account Type | Standard Domain User |
| Security Group | CORP\SG-IT |
| Authentication Status | Successful |

### Identity Verification

```powershell
whoami
```

Result:

```text
corp\james.miller
```

### Security Group Verification

```powershell
whoami /groups
```

The employee's security token confirmed membership
in the CORP\SG-IT departmental security group.

The account operated with standard user privileges.

### Employee Authentication Status

| Employee | Department | Account Provisioning | Workstation Authentication |
|---|---|---|---|
| James Miller | IT | Completed | Passed |
| Sarah Wilson | HR | Completed | Pending |
| Michael Brown | Finance | Completed | Pending |

## Least-Privilege Access Validation

Administrative access restrictions were tested
while signed in as James Miller on PC01.

### Administrative Privilege Verification

```powershell
([Security.Principal.WindowsPrincipal] `
[Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
[Security.Principal.WindowsBuiltInRole]::Administrator)
```

Result:

```text
False
```

The result confirmed that the current employee
session did not possess active administrator
privileges.

### Restricted Administrative Access

An administrative command was executed from
the standard employee session.

```powershell
net session
```

Result:

```text
System error 5 has occurred.

Access is denied.
```

The command was denied as expected because
the employee did not possess the required
administrative privileges.

### User Account Control Verification

An attempt was made to launch Windows PowerShell
with administrative privileges.

Windows User Account Control displayed a credential
prompt requiring an authorised administrator
username and password.

The elevation request was cancelled without
providing administrator credentials.

This confirmed that the employee could not
elevate privileges without authorised credentials.

### Access Control Validation Results

| Security Test | Expected Result | Actual Result |
|---|---|---|
| Domain authentication | Successful | Passed |
| Departmental group membership | SG-IT present | Passed |
| Administrator privilege check | False | Passed |
| Administrative command | Access denied | Passed |
| UAC elevation request | Administrator credentials required | Passed |

These results demonstrate least-privilege
enforcement for the tested employee account.

## Security Controls

- Standard domain user accounts.
- Department-based security group membership.
- Unique temporary passwords.
- Mandatory password change at first login.
- No unexpected privileged group memberships observed.
- Separation of users, groups and computers.
- Accidental deletion protection for organisational units.
- Secure administrator credential handling.
- Workstation domain trust verification.
- Standard employee privilege enforcement.
- Restricted administrative command execution.
- UAC administrator credential protection.
- Private and isolated virtual network.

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

- hostname
- ipconfig
- ping
- nslookup
- nltest
- whoami
- whoami /groups
- net session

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
| IT employee security group verification | Passed |
| Standard user privilege verification | Passed |
| Administrative access restriction | Passed |
| UAC credential protection | Passed |
| HR employee authentication | Pending |
| Finance employee authentication | Pending |
| First-login password change validation for all employees | Pending |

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

## Recovery Snapshots

| Virtual Machine | Snapshot | Purpose |
|---|---|---|
| DC01 | DC01-AD-DNS-Baseline | Validated Active Directory and DNS configuration |
| DC01 | DC01-AD-User-Provisioning-Complete | Completed employee provisioning |
| PC01 | PC01-Domain-Joined-Baseline | Validated workstation domain integration |

Snapshots provide recovery points before implementing
additional Active Directory configurations, shared
folder permissions and Group Policy settings.

### Workstation Baseline Snapshot

![Workstation baseline snapshot](../07-screenshots/78-pc01-domain-joined-baseline-snapshot.png)

## Related Support Tickets

| Ticket | Description | Status |
|---|---|---|
| [REQ-001](../04-support-tickets/REQ-001-employee-onboarding.md) | Employee onboarding | Provisioned - IT User Login Validated |
| [INC-006](../04-support-tickets/INC-006-workstation-domain-join-issue.md) | Workstation domain join issue | Resolved |

REQ-001 represents a simulated employee onboarding
service request.

INC-006 represents an actual technical issue
encountered during the configuration of the lab.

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
- Principle of least privilege.
- Administrative access validation.
- User Account Control verification.
- Incident management.
- Service request management.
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
- [x] Verify standard user privileges.
- [x] Verify restricted administrative access.
- [x] Verify UAC credential protection.
- [x] Create workstation baseline snapshot.
- [ ] Validate HR employee authentication.
- [ ] Validate Finance employee authentication.
- [ ] Complete first-login password change validation.

### Advanced Identity and Access Management

- [ ] Configure departmental shared folders.
- [ ] Configure SMB share permissions.
- [ ] Configure NTFS permissions.
- [ ] Validate role-based resource access.
- [ ] Configure Group Policy Objects.
- [ ] Simulate employee password reset.
- [ ] Simulate account lockout and unlocking.
- [ ] Simulate employee offboarding.

## Next Step

Complete authentication testing for the remaining
HR and Finance employee accounts.

Configure departmental shared folders on DC01
and implement SMB and NTFS permissions using
Active Directory security groups.

Validate authorised and unauthorised resource
access from PC01 to demonstrate role-based
access control and least-privilege enforcement.

## Disclaimer

This Active Directory environment is part of a
personal enterprise IT support home lab.

All employee accounts and departmental identities
are fictional.

The environment is isolated from production
infrastructure and is intended for practical
learning and technical skills development.
