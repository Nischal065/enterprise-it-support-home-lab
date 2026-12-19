# Active Directory Administration

## Objective

Implement a structured Active Directory environment
to simulate enterprise identity management, employee
provisioning and role-based access control.

## Environment

| Component | Configuration |
|---|---|
| Server | DC01 |
| Operating System | Windows Server 2022 |
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Server IP | 192.168.50.10 |
| Administration Tools | ADUC and PowerShell |

## Organisational Unit Structure

    corp.example.test
    └── CORP
        ├── Computers
        ├── Groups
        └── Users
            ├── Finance
            ├── HR
            └── IT

Custom organisational units were created to separate
employee accounts, security groups and workstations
from default Active Directory containers.

Accidental deletion protection was configured during
OU creation.

## Departmental Security Groups

| Group | Scope | Category |
|---|---|---|
| SG-IT | Global | Security |
| SG-HR | Global | Security |
| SG-Finance | Global | Security |

Security groups were created using both graphical
administration tools and PowerShell.

## Employee Provisioning

| Employee | Username | Department | Group |
|---|---|---|---|
| James Miller | james.miller | IT | SG-IT |
| Sarah Wilson | sarah.wilson | HR | SG-HR |
| Michael Brown | michael.brown | Finance | SG-Finance |

All accounts are fictional and created for lab purposes.

## Security Controls

- Standard domain user accounts
- Department-based security group membership
- Unique temporary passwords
- Mandatory password change at first login
- No unexpected privileged group memberships observed
- Separation of users, groups and computers

## PowerShell Commands Used

- New-ADOrganizationalUnit
- Get-ADOrganizationalUnit
- New-ADGroup
- Set-ADGroup
- Get-ADGroup
- New-ADUser
- Set-ADUser
- Add-ADGroupMember
- Get-ADUser
- Get-ADGroupMember
- Get-ADPrincipalGroupMembership
- Read-Host -AsSecureString

## Validation Results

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
| Workstation authentication | Pending |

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

## Skills Demonstrated

- Active Directory administration
- Identity and access management
- Employee account provisioning
- PowerShell administration
- Role-based access control
- Principle of least privilege
- Technical documentation
- Post-configuration validation

## Related Support Request

[REQ-001 - Employee Onboarding](../04-support-tickets/REQ-001-employee-onboarding.md)

## Next Step

Deploy Windows 11 Enterprise, join PC01 to the
domain and validate employee authentication and
first-login password changes.
