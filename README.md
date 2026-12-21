
# Enterprise IT Support & Security Home Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Platform](https://img.shields.io/badge/Platform-VMware-orange)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Deployed-green)
![DNS](https://img.shields.io/badge/DNS-Health%20Check%20Passed-green)
![IAM](https://img.shields.io/badge/IAM-Configured-green)
![Windows 11](https://img.shields.io/badge/Windows%2011-Domain%20Joined-green)
![Secure Channel](https://img.shields.io/badge/Secure%20Channel-Verified-green)
![Employee Authentication](https://img.shields.io/badge/Employee%20Authentication-3%2F3%20Validated-green)
![Least Privilege](https://img.shields.io/badge/Least%20Privilege-Validated-green)
![Onboarding](https://img.shields.io/badge/REQ--001-Closed-green)
![File Services](https://img.shields.io/badge/File%20Services-Next-orange)
![Group Policy](https://img.shields.io/badge/Group%20Policy-Planned-lightgrey)

## Overview

This project simulates a small enterprise IT environment
to develop practical skills in Level 1 IT support,
systems administration, networking and cybersecurity.

The lab focuses on hands-on technical troubleshooting,
identity and access management, endpoint administration,
incident documentation and customer-focused IT support.

The environment is being developed using VMware
Workstation Pro, Windows Server 2022, Active Directory
and Windows 11 Enterprise.

The project combines actual infrastructure troubleshooting
with simulated enterprise support scenarios to develop
practical technical and problem-solving skills.

## Project Status

**In Progress - Phases 1 to 4 completed.**

Core infrastructure, Active Directory, DNS, employee
provisioning, workstation domain integration and
employee authentication validation have been completed.

The domain controller is operational, essential domain
services have been verified, and DNS health checks
have passed.

Departmental organisational units, security groups and
three fictional employee accounts have been configured
and verified.

The Windows 11 Enterprise workstation has been
successfully deployed and joined to the Active
Directory domain.

Domain membership, secure channel functionality,
domain controller discovery and computer organisational
unit placement have been verified.

All three employees have completed domain authentication,
first-login password changes, departmental security
group verification and least-privilege testing.

Administrative privilege checks returned False,
and the tested administrative command was denied
for all three employee accounts.

The employee onboarding service request REQ-001
has been closed.

The next major stage focuses on departmental shared
folders, SMB permissions, NTFS permissions and
role-based resource access.

### Project Milestones

| Phase | Description | Status |
|---|---|---|
| 1 | Infrastructure Deployment | Completed |
| 2 | Active Directory and DNS | Completed |
| 3 | Identity and Access Management | Completed |
| 4 | Workstation Deployment | Completed |
| 5 | File Services and Access Management | Next |
| 6 | Group Policy and IT Support | Planned |
| 7 | Endpoint Security and Monitoring | Planned |

### Current Achievements

| Metric | Result |
|---|---|
| Virtual machines deployed | 2 |
| Active Directory domains deployed | 1 |
| Domain-joined workstations | 1 |
| Departmental security groups | 3 |
| Employee accounts provisioned | 3 of 3 |
| Employee authentication validated | 3 of 3 |
| First-login password changes completed | 3 of 3 |
| Employee least-privilege tests completed | 3 of 3 |
| Actual lab incidents documented | 3 |
| Actual lab incidents resolved | 2 |
| Actual lab incidents mitigated | 1 |
| Simulated service requests closed | 1 |
| Project phases completed | 4 of 7 |

## Technologies

| Technology | Purpose | Status |
|---|---|---|
| VMware Workstation Pro | Virtualisation | Configured |
| Windows Server 2022 | Server administration | Deployed |
| Windows 11 Enterprise | Employee workstation | Domain Joined |
| Active Directory | Identity and access management | Deployed |
| DNS | Network name resolution | Configured |
| PowerShell | Administration and troubleshooting | In use |
| ADUC | Active Directory graphical administration | In use |
| Kerberos | Domain authentication | Operational |
| LDAP | Directory services | Operational |
| User Account Control | Administrative access protection | Validated |
| SMB | Network file sharing | Planned |
| NTFS Permissions | File and folder access management | Planned |
| Group Policy | Centralised endpoint management | Planned |
| Windows Event Viewer | Security event investigation | Planned |
| Microsoft Defender | Endpoint security | Planned |
| GitHub | Technical documentation | In use |

## Lab Architecture

```mermaid
flowchart TD
    A["Physical Laptop"]
    B["VMware Workstation Pro"]
    C["VMnet2 - Host-only Network<br/>192.168.50.0/24"]
    D["DC01 - Windows Server 2022<br/>192.168.50.10"]
    E["PC01 - Windows 11 Enterprise<br/>192.168.50.20"]
    F["Active Directory Domain Services"]
    G["DNS Server"]
    H["Organisational Units"]
    I["Departmental Security Groups"]
    J["Domain: corp.example.test"]
    K["James Miller - IT"]
    L["Sarah Wilson - HR"]
    M["Michael Brown - Finance"]
    N["Departmental File Shares - Planned"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> F
    D --> G
    F --> H
    F --> I
    F --> J
    E -. Domain Membership .-> J
    I --> K
    I --> L
    I --> M
    K --> E
    L --> E
    M --> E
    D -.-> N
```

Both virtual machines operate within an isolated
VMware host-only network without configured
internet access.

PC01 provides a shared testing platform for the
three fictional departmental employee accounts.

Each employee authenticates separately using
their assigned Active Directory credentials.

## Environment Summary

| Component | Configuration |
|---|---|
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Domain Controller | DC01 |
| Server Operating System | Windows Server 2022 Standard Evaluation |
| Domain Functional Level | Windows Server 2016 |
| Forest Functional Level | Windows Server 2016 |
| Domain Controller IP | 192.168.50.10 |
| Employee Workstation | PC01 |
| Workstation Operating System | Windows 11 Enterprise Evaluation |
| Workstation IP | 192.168.50.20 |
| Workstation Domain Membership | Joined |
| Workstation Secure Channel | Healthy |
| Workstation OU | CORP/Computers |
| Network | VMnet2 - Host-only |
| Subnet | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| DNS Server | 192.168.50.10 |
| VMware DHCP | Disabled |
| IPv6 Protocol | Enabled |
| VMware Tools | Installed on both virtual machines |
| Hypervisor | VMware Workstation Pro |

### Virtual Machine Resources

| Resource | DC01 | PC01 |
|---|---|---|
| Virtual CPUs | 4 | 4 |
| RAM | 8 GB | 8 GB |
| Virtual Disk | 80 GB | 80 GB |
| Network Adapter | VMnet2 | VMnet2 |
| Deployment Status | Operational | Operational |

Detailed configuration is available in
[Lab Environment](01-lab-setup/environment.md).

## Identity and Access Management

### Organisational Unit Structure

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

The organisational unit structure separates employee
accounts, security groups and workstation objects to
support structured administration and future Group
Policy deployment.

Accidental deletion protection was configured
during organisational unit creation.

Following successful domain integration, PC01
was moved from the default Computers container
into the custom CORP Computers organisational unit.

### Departmental Security Groups

| Security Group | Department | Purpose |
|---|---|---|
| SG-IT | Information Technology | IT department access management |
| SG-HR | Human Resources | HR department access management |
| SG-Finance | Finance | Finance department access management |

Departmental security groups have been created to
support group-based resource access and least-privilege
administration.

Resource permissions will be configured and tested
during the shared folder administration phase.

### Employee Accounts

| Employee | Username | Department | Security Group |
|---|---|---|---|
| James Miller | james.miller | IT | SG-IT |
| Sarah Wilson | sarah.wilson | HR | SG-HR |
| Michael Brown | michael.brown | Finance | SG-Finance |

All employee identities are fictional and created
for educational purposes.

### Account Security Configuration

- Employee accounts are enabled.
- Department attributes are configured.
- Accounts are assigned to departmental organisational units.
- Departmental security group memberships are configured.
- Temporary passwords are assigned securely.
- Password changes at first login are configured.
- First-login password changes have been completed.
- Employee accounts retain standard domain user privileges.
- No unexpected privileged group memberships were observed.
- Administrative credentials are protected.

### Group Membership Verification

| Employee | Verified Active Directory Group Membership |
|---|---|
| James Miller | Domain Users, SG-IT |
| Sarah Wilson | Domain Users, SG-HR |
| Michael Brown | Domain Users, SG-Finance |

Employee group memberships were verified using
Active Directory PowerShell commands.

Departmental security group memberships were
subsequently verified from each employee's
workstation session.

### Employee Authentication Status

| Employee | Account Provisioning | Domain Authentication | First-Login Password Change | Least-Privilege Testing |
|---|---|---|---|---|
| James Miller | Completed | Passed | Completed | Passed |
| Sarah Wilson | Completed | Passed | Completed | Passed |
| Michael Brown | Completed | Passed | Completed | Passed |

Detailed documentation is available in
[Active Directory Administration](02-active-directory/README.md).

## Workstation Deployment and Domain Integration

The Windows 11 Enterprise workstation was successfully
deployed and configured to communicate with the
Active Directory domain controller.

### Workstation Configuration

| Component | Configuration |
|---|---|
| Hostname | PC01 |
| Operating System | Windows 11 Enterprise Evaluation |
| Firmware | UEFI |
| Secure Boot | Enabled |
| TPM | Enabled |
| Virtual Disk Controller | NVMe |
| IPv4 Address | 192.168.50.20 |
| DNS Server | 192.168.50.10 |
| Domain | corp.example.test |
| Domain Controller | DC01 |
| Domain Membership | Joined |
| Secure Channel | Healthy |
| Organisational Unit | CORP/Computers |

### Pre-Domain Join Validation

The following checks were completed before
joining the workstation to the domain:

- Static IPv4 configuration.
- Workstation DNS configuration.
- Connectivity to DC01.
- DNS forward resolution.
- LDAP SRV record resolution.
- TCP connectivity to LDAP port 389.

### Domain Join and Verification

PC01 was successfully joined to the Active
Directory domain using PowerShell.

An authentication error occurred during the
initial domain join attempt.

The issue was resolved by retrying the operation
using explicitly specified domain administrator
credentials on PC01.

Following the workstation restart, the following
checks were completed:

- Domain membership verification.
- Secure channel verification.
- Domain controller discovery.
- Computer object verification.
- Computer organisational unit placement.

### Domain Integration Results

| Validation | Result |
|---|---|
| Computer Name | PC01 |
| Domain | corp.example.test |
| PartOfDomain | True |
| Secure Channel | True |
| Discovered Domain Controller | DC01 |
| Domain Controller IP | 192.168.50.10 |
| Computer Organisational Unit | CORP/Computers |

### Domain Membership Verification

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

### Secure Channel Verification

```powershell
Test-ComputerSecureChannel -Verbose
```

Result:

```text
True
```

### Domain Controller Discovery

```powershell
nltest /dsgetdc:corp.example.test
```

### Computer Object Placement

```text
CN=PC01,OU=Computers,OU=CORP,DC=corp,DC=example,DC=test
```

The domain join troubleshooting process is
documented in
[INC-006 - Workstation Domain Join Issue](04-support-tickets/INC-006-workstation-domain-join-issue.md).

## Employee Authentication and Least-Privilege Validation

James Miller, Sarah Wilson and Michael Brown
successfully authenticated on PC01 using their
respective Active Directory domain accounts.

### Employee Sessions

| Employee | Domain Username | Security Group | Account Type |
|---|---|---|---|
| James Miller | CORP\james.miller | CORP\SG-IT | Standard Domain User |
| Sarah Wilson | CORP\sarah.wilson | CORP\SG-HR | Standard Domain User |
| Michael Brown | CORP\michael.brown | CORP\SG-Finance | Standard Domain User |

### First-Login Password Change

Each employee account was configured with a
temporary password and a mandatory password
change requirement.

All three employees completed the planned
first-login password change process.

Passwords and other sensitive credentials
are excluded from public documentation.

### Identity Verification

```powershell
hostname
whoami
$env:USERDOMAIN
$env:LOGONSERVER
```

| Employee | Verified Identity | Authentication |
|---|---|---|
| James Miller | corp\james.miller | Passed |
| Sarah Wilson | corp\sarah.wilson | Passed |
| Michael Brown | corp\michael.brown | Passed |

### Security Group Verification

```powershell
whoami /groups
```

| Employee | SG-IT | SG-HR | SG-Finance |
|---|---|---|---|
| James Miller | Present | Absent | Absent |
| Sarah Wilson | Absent | Present | Absent |
| Michael Brown | Absent | Absent | Present |

Employee security tokens were inspected to verify
appropriate departmental group membership and
identify unexpected privileged group memberships.

### Administrative Privilege Verification

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

Expected and observed result:

```text
False
```

| Employee | Active Administrator Privileges |
|---|---|
| James Miller | False |
| Sarah Wilson | False |
| Michael Brown | False |

The tested employee sessions did not possess
active administrator privileges.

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

| Employee | Administrative Command Result |
|---|---|
| James Miller | Access denied |
| Sarah Wilson | Access denied |
| Michael Brown | Access denied |

The administrative command was denied as expected
for all three employees.

### User Account Control Verification

An attempt was made to launch Windows PowerShell
with administrative privileges while signed in
as James Miller.

Windows User Account Control displayed a credential
prompt requiring an authorised administrator
username and password.

The elevation request was cancelled without
providing administrator credentials.

This specific UAC credential prompt test was
performed using the IT employee account.

### Security Validation Summary

| Security Test | IT | HR | Finance |
|---|---|---|---|
| Domain authentication | Passed | Passed | Passed |
| First-login password change | Passed | Passed | Passed |
| Departmental group membership | Passed | Passed | Passed |
| Administrator privilege check | Passed | Passed | Passed |
| Administrative command restriction | Passed | Passed | Passed |

These results demonstrate successful domain
authentication and least-privilege enforcement
for the tested administrative operations.

Departmental file and folder access permissions
will be configured and tested separately.

The completed employee onboarding process is
documented in
[REQ-001 - Employee Onboarding](04-support-tickets/REQ-001-employee-onboarding.md).

## Project Roadmap

### Phase 1 - Infrastructure Deployment

- [x] Project planning and technology selection
- [x] Host hardware assessment
- [x] Virtual machine resource allocation
- [x] Windows Server 2022 installation
- [x] Virtual machine boot troubleshooting
- [x] VMware Tools installation and troubleshooting
- [x] Private virtual network configuration
- [x] Static IPv4 configuration

### Phase 2 - Active Directory and DNS

- [x] Active Directory Domain Services installation
- [x] Domain controller promotion
- [x] DNS server deployment
- [x] Forward lookup verification
- [x] Reverse lookup zone configuration
- [x] PTR record configuration
- [x] LDAP SRV record verification
- [x] DNS troubleshooting and mitigation
- [x] Domain controller DNS health verification
- [x] Active Directory and DNS baseline snapshot

### Phase 3 - Identity and Access Management

- [x] Organisational unit creation
- [x] Departmental security group creation
- [x] Employee account provisioning
- [x] Department attribute configuration
- [x] Departmental security group membership
- [x] First-login password change configuration
- [x] Group membership privilege verification
- [x] Employee account security validation
- [x] Employee provisioning baseline snapshot

### Phase 4 - Workstation Deployment

- [x] Windows 11 Enterprise installation
- [x] VMware Tools installation on workstation
- [x] Workstation hostname configuration
- [x] Workstation static IPv4 configuration
- [x] Workstation DNS configuration
- [x] Server and workstation connectivity verification
- [x] LDAP port connectivity verification
- [x] Active Directory domain joining
- [x] Domain join authentication troubleshooting
- [x] Domain membership verification
- [x] Secure channel verification
- [x] Domain controller discovery
- [x] Workstation organisational unit assignment
- [x] Workstation baseline snapshot
- [x] IT employee domain authentication
- [x] HR employee domain authentication
- [x] Finance employee domain authentication
- [x] First-login password change validation
- [x] IT employee security group verification
- [x] HR employee security group verification
- [x] Finance employee security group verification
- [x] Standard user privilege verification for all employees
- [x] Administrative access restriction verification
- [x] IT employee UAC credential protection verification
- [x] Employee onboarding validation
- [x] REQ-001 service request closure
- [x] Employee authentication baseline snapshot

### Phase 5 - File Services and Access Management

- [ ] File services availability verification
- [ ] Departmental shared folder creation
- [ ] SMB share configuration
- [ ] Share permissions configuration
- [ ] NTFS permissions configuration
- [ ] Department-based resource access configuration
- [ ] Authorised access verification
- [ ] Unauthorised access verification
- [ ] Employee file creation and modification testing
- [ ] Network drive mapping
- [ ] Shared folder access troubleshooting
- [ ] INC-005 shared folder access incident
- [ ] File services documentation
- [ ] File services baseline snapshot

### Phase 6 - Group Policy and IT Support

- [ ] Group Policy Object creation
- [ ] User-based Group Policy configuration
- [ ] Computer-based Group Policy configuration
- [ ] Group Policy application verification
- [ ] Group Policy troubleshooting
- [ ] Employee password reset
- [ ] Account lockout investigation
- [ ] Account unlocking
- [ ] Employee offboarding
- [ ] PowerShell administration scripts
- [ ] Knowledge base documentation

### Phase 7 - Endpoint Security and Monitoring

- [ ] Failed login investigation
- [ ] Windows Event Viewer analysis
- [ ] Microsoft Defender verification
- [ ] Windows Firewall verification
- [ ] Security auditing
- [ ] Security incident documentation
- [ ] Endpoint security validation
- [ ] Final project validation

## Support Ticket Portfolio

### Actual Lab Incidents

These incidents occurred during the deployment and
configuration of the virtual lab environment.

| Ticket | Incident | Status |
|---|---|---|
| INC-000 | Virtual machine boot failure | Resolved |
| INC-002 | DNS resolution timeouts | Mitigated |
| [INC-006](04-support-tickets/INC-006-workstation-domain-join-issue.md) | Workstation domain join issue | Resolved |

### Enterprise Support Scenarios

These scenarios simulate common employee support
requests and security incidents.

| Ticket | Scenario | Status |
|---|---|---|
| [REQ-001](04-support-tickets/REQ-001-employee-onboarding.md) | New employee onboarding | Closed |
| INC-003 | Employee password reset | Planned |
| INC-004 | Locked Active Directory account | Planned |
| INC-005 | Shared folder access issue | Planned |
| SEC-001 | Failed login investigation | Planned |
| REQ-002 | Employee offboarding | Planned |

### Incident Summary

#### INC-000 - Virtual Machine Boot Failure

The virtual machine failed to boot because an
incorrect Windows Server Languages and Optional
Features ISO was attached.

The issue was resolved by replacing the incorrect
ISO with bootable Windows Server 2022 installation
media.

Successful operating system installation confirmed
the resolution.

#### INC-002 - DNS Resolution Timeouts

DNS queries returned intermittent timeouts and
an unknown DNS server name during initial
domain controller validation.

Troubleshooting included:

- DNS client configuration inspection.
- Forward DNS record verification.
- LDAP SRV record verification.
- Reverse lookup zone inspection.
- Reverse lookup zone creation.
- PTR record configuration.
- DNS client server address configuration.
- IPv6 DNS server configuration inspection.
- DNS suffix search behaviour investigation.
- Domain controller DNS health verification.

Forward and reverse DNS resolution were verified
using absolute DNS queries.

The domain controller passed DNS health checks.

The incident is classified as mitigated because
the exact cause of all default nslookup delays
has not been conclusively established.

#### INC-006 - Workstation Domain Join Issue

The Windows 11 workstation failed to join the
Active Directory domain during the initial
domain integration attempt.

The following authentication error was returned:

> The user name or password is incorrect.

Troubleshooting included:

- Network connectivity verification.
- DNS resolution verification.
- LDAP service connectivity verification.
- Authentication error investigation.
- Target workstation verification.
- Explicit domain administrator credential selection.
- Domain join retry.
- Workstation restart.
- Domain membership verification.
- Secure channel verification.
- Domain controller discovery.

The issue was resolved by retrying the domain
join operation on PC01 using explicitly specified
domain administrator credentials.

The exact reason for the original credential
rejection was not conclusively established.

Post-resolution validation confirmed successful
domain membership and a healthy secure channel.

PC01 was subsequently moved into the custom
CORP Computers organisational unit.

#### REQ-001 - New Employee Onboarding

Three fictional employee accounts were provisioned
for the IT, HR and Finance departments.

The onboarding process included:

- Organisational unit creation.
- Departmental security group creation.
- Employee account provisioning.
- Department attribute configuration.
- Departmental group membership assignment.
- Temporary password configuration.
- Mandatory first-login password change configuration.
- Account enabled status verification.
- Group membership privilege verification.
- Workstation domain authentication.
- First-login password change validation.
- Workstation security group verification.
- Least-privilege access verification.
- Administrative access restriction verification.
- IT employee UAC credential protection verification.

All three employee accounts were provisioned
and successfully authenticated on PC01.

Departmental security group memberships were
verified for each employee.

Administrative privilege checks returned False
for all three employee sessions.

Attempts to execute the tested administrative
command were denied as expected.

All planned employee onboarding validation
activities have been completed.

The service request has been closed.

Departmental file and folder permissions remain
outside the completed onboarding scope and will
be configured during Phase 5.

## Troubleshooting Methodology

Each support incident follows a structured approach:

1. Identify and document the reported issue.
2. Collect relevant system information.
3. Investigate potential causes.
4. Identify the root cause where possible.
5. Implement an appropriate resolution.
6. Verify system functionality.
7. Document findings and remaining limitations.
8. Communicate the outcome clearly.

The project distinguishes between confirmed
root causes, suspected contributing factors
and unresolved technical limitations.

## Technical Validation

### Infrastructure and Network Validation

| Validation Test | Result |
|---|---|
| Host hardware assessment | Passed |
| Windows Server deployment | Passed |
| Virtual machine boot verification | Passed |
| VMware Tools service verification | Passed |
| Private virtual network configuration | Configured |
| Static IPv4 configuration | Passed |
| Network adapter status | Up |
| Windows 11 workstation deployment | Passed |
| Workstation network configuration | Passed |
| Workstation connectivity to DC01 | Passed |
| Workstation DNS configuration | Passed |
| LDAP port 389 connectivity | Passed |

### Active Directory and DNS Validation

| Validation Test | Result |
|---|---|
| Active Directory deployment | Passed |
| Domain controller promotion | Passed |
| Global Catalog verification | Passed |
| Active Directory Domain Services | Running |
| DNS Server service | Running |
| Kerberos Key Distribution Center | Running |
| Netlogon service | Running |
| DNS forward resolution | Passed with known limitation |
| DNS reverse resolution | Passed |
| LDAP SRV record verification | Passed |
| Domain controller connectivity | Passed |
| Domain controller DNS health | Passed |
| Domain DNS health | Passed |

### Identity and Access Management Validation

| Validation Test | Result |
|---|---|
| Organisational unit structure | Passed |
| Departmental security groups | Passed |
| Employee account provisioning | Passed |
| Employee department attributes | Passed |
| Employee account enabled status | Passed |
| Departmental group membership | Passed |
| First-login password change configuration | Passed |
| Group membership privilege verification | Passed |
| IT employee authentication | Passed |
| HR employee authentication | Passed |
| Finance employee authentication | Passed |
| First-login password change validation | Completed |
| Employee onboarding | Closed |
| Department-based resource access | Planned |
| Employee offboarding | Planned |

### Endpoint Validation

| Validation Test | Result |
|---|---|
| Windows 11 deployment | Passed |
| Workstation VMware Tools installation | Passed |
| Workstation hostname configuration | Passed |
| Workstation network configuration | Passed |
| Workstation DNS resolution | Passed |
| Workstation domain joining | Passed |
| Domain membership verification | Passed |
| Secure channel verification | Passed |
| Domain controller discovery | Passed |
| Computer organisational unit placement | Passed |
| IT domain user authentication | Passed |
| HR domain user authentication | Passed |
| Finance domain user authentication | Passed |
| Employee security group verification | Passed for all employees |
| Standard user privilege verification | Passed for all employees |
| Restricted administrative access | Passed for all employees |
| IT employee UAC credential protection | Passed |
| Workstation baseline snapshot | Completed |
| Employee authentication baseline snapshot | Completed |
| Shared folder access | Planned |
| NTFS permissions | Planned |
| Group Policy application | Planned |
| Endpoint security verification | Planned |

## Known Limitations

### DNS Resolution Behaviour

Default nslookup queries without a trailing dot
may experience DNS resolution delays.

Absolute DNS queries and queries using the
-nosearch option completed without observed
timeouts.

DNS suffix searching is a suspected contributing
factor, but the exact cause of all delays has
not been conclusively established.

Essential Active Directory DNS records were
verified, and domain controller DNS health
checks passed.

Further details are documented in INC-002.

### Infrastructure Limitations

- A single domain controller without redundancy.
- An isolated host-only network without configured
  internet access.
- A single employee workstation.
- Windows Server and Windows 11 Evaluation editions.
- No independent backup or disaster recovery infrastructure.

### Access Management Limitations

- Departmental resource permissions are not yet configured.
- SMB share permissions are not yet implemented.
- NTFS permissions are not yet implemented.
- Group Policy configuration is not yet completed.
- Endpoint security auditing is not yet completed.

Employee authentication and departmental group
membership do not automatically enforce resource
access restrictions.

File and folder permissions must be configured
and validated separately.

### File Services Architecture

Departmental file services are planned to be
implemented on DC01 to reduce virtual machine
resource requirements.

Production enterprise environments would generally
separate file services from domain controller
infrastructure.

These limitations reflect the current development
stage and educational scope of the lab environment.

## Virtual Machine Recovery Snapshots

Snapshots are created before major infrastructure
and security configuration changes to provide
controlled recovery points.

| Virtual Machine | Snapshot Name | Purpose |
|---|---|---|
| DC01 | Pre-Active-Directory | Recovery before Active Directory deployment |
| DC01 | DC01-AD-DNS-Baseline | Validated AD DS and DNS configuration |
| DC01 | DC01-AD-User-Provisioning-Complete | Completed employee provisioning |
| PC01 | PC01-Domain-Joined-Baseline | Validated workstation domain integration |
| PC01 | PC01-Employee-Authentication-Complete | Completed employee authentication and least-privilege validation |

### Employee Authentication Recovery Baseline

The latest PC01 snapshot preserves the
workstation state following:

- Successful domain membership.
- Healthy secure channel.
- Domain controller discovery.
- Computer organisational unit placement.
- IT employee authentication.
- HR employee authentication.
- Finance employee authentication.
- First-login password change validation.
- Departmental security group verification.
- Standard user privilege verification.
- Administrative access restriction verification.

This baseline provides a workstation recovery
point before implementing departmental file
services and Group Policy configurations.

Snapshots provide lab recovery points but do not
replace independent system backups.

Restoring an older domain-joined workstation
snapshot may require secure channel verification
or repair.

## PowerShell Administration

PowerShell is used throughout the project for
system configuration, administration, troubleshooting
and post-change verification.

### Infrastructure and Network Commands

| Command | Purpose |
|---|---|
| Get-ComputerInfo | Operating system and system information |
| Get-NetAdapter | Network adapter inspection |
| Get-NetIPConfiguration | Network configuration inspection |
| ipconfig /all | Detailed TCP/IP configuration |
| Get-Service | Windows service verification |
| ping | Network connectivity verification |
| Test-NetConnection | TCP connectivity verification |
| nslookup | DNS resolution testing |
| Get-DnsClientServerAddress | DNS client configuration inspection |
| Get-DnsServerZone | DNS zone inspection |
| dcdiag /test:dns | Domain controller DNS health verification |

### Active Directory Administration Commands

| Command | Purpose |
|---|---|
| Get-ADDomain | Domain configuration verification |
| Get-ADDomainController | Domain controller verification |
| New-ADOrganizationalUnit | Organisational unit creation |
| Get-ADOrganizationalUnit | Organisational unit verification |
| New-ADGroup | Security group creation |
| Get-ADGroup | Security group inspection |
| Set-ADGroup | Security group configuration |
| New-ADUser | Employee account creation |
| Set-ADUser | Employee account configuration |
| Get-ADUser | Employee account verification |
| Add-ADGroupMember | Security group membership assignment |
| Get-ADGroupMember | Group membership verification |
| Get-ADPrincipalGroupMembership | Employee group membership verification |
| Get-ADComputer | Computer object verification |
| Read-Host -AsSecureString | Secure password input |

### Workstation and Authentication Commands

| Command | Purpose |
|---|---|
| Get-Credential | Secure credential collection |
| Add-Computer | Active Directory domain joining |
| Restart-Computer | Apply workstation configuration changes |
| Get-CimInstance | Computer system and domain information |
| Test-ComputerSecureChannel | Domain trust relationship verification |
| nltest /dsgetdc | Domain controller discovery |
| hostname | Workstation identity verification |
| whoami | Current user identity verification |
| whoami /groups | Current security group membership |
| $env:USERDOMAIN | Domain identity verification |
| $env:LOGONSERVER | Logon server identification |
| WindowsPrincipal.IsInRole | Administrative privilege verification |
| net session | Administrative access restriction testing |

## Selected Technical Evidence

The following screenshots demonstrate major
configuration and validation milestones.

### Active Directory Organisational Structure

![Active Directory OU structure](07-screenshots/40-active-directory-ou-structure.png)

### Departmental Security Groups

![Departmental security groups](07-screenshots/43-departmental-security-groups.png)

### Employee Account Provisioning

![Employee account verification](07-screenshots/46-employee-accounts-verification.png)

### Successful Workstation Domain Join

![Workstation domain join](07-screenshots/67-pc01-domain-join-success.png)

### Domain Membership and Secure Channel Verification

![Domain membership verification](07-screenshots/68-pc01-domain-membership-verification.png)

### Computer Organisational Unit Placement

![Computer OU placement](07-screenshots/71-pc01-computer-ou-aduc.png)

### IT Employee Security Group Verification

![IT employee security group verification](07-screenshots/74-employee-security-group-verification.png)

### Workstation Baseline Snapshot

![Workstation baseline snapshot](07-screenshots/78-pc01-domain-joined-baseline-snapshot.png)

### HR Employee Authentication

![HR employee authentication](07-screenshots/80-hr-employee-domain-login-verification.webp)

### HR Employee Security Group Verification

![HR employee security group verification](07-screenshots/81-hr-employee-security-group-verification.webp)

### HR Employee Least-Privilege Verification

![HR employee least-privilege verification](07-screenshots/82-hr-employee-least-privilege-verification.webp)

### Finance Employee Authentication

![Finance employee authentication](07-screenshots/84-finance-employee-domain-login-verification.webp)

### Finance Employee Security Group Verification

![Finance employee security group verification](07-screenshots/85-finance-employee-security-group-verification.webp)

### Finance Employee Least-Privilege Verification

![Finance employee least-privilege verification](07-screenshots/86-finance-employee-least-privilege-verification.webp)

### Employee Authentication Recovery Snapshot

![Employee authentication recovery snapshot](07-screenshots/87-pc01-employee-authentication-complete-snapshot.png)

Additional screenshots and detailed technical
evidence are available in the relevant project
documentation and support tickets.

## Practical Skills Demonstrated

### Systems Administration

- Windows Server installation and configuration
- Windows 11 Enterprise deployment
- VMware virtual machine administration
- Virtual machine resource allocation
- UEFI boot troubleshooting
- Installation media verification
- VMware Tools installation and troubleshooting
- Windows service management
- Active Directory deployment
- Domain controller configuration
- Windows workstation administration
- Active Directory domain integration
- Computer object administration
- Virtual machine snapshot management

### Identity and Access Management

- Active Directory Users and Computers (ADUC)
- Organisational unit administration
- Departmental security group management
- Employee account provisioning
- Employee department attribute configuration
- Group-based identity management
- Temporary password configuration
- Mandatory first-login password change configuration
- First-login password change validation
- Least-privilege group membership verification
- Employee domain authentication
- Computer organisational unit assignment
- Domain trust relationship verification
- Employee security token verification
- Administrative privilege validation
- Restricted administrative command testing
- User Account Control verification
- Employee onboarding documentation
- Employee onboarding service request closure

### Networking

- TCP/IP configuration
- Static IPv4 addressing
- Private virtual networking
- VMware host-only network configuration
- DNS client configuration
- DNS forward and reverse lookup
- DNS A, PTR and SRV records
- Reverse lookup zone configuration
- LDAP connectivity verification
- TCP port connectivity testing
- Domain controller discovery
- Structured network troubleshooting

### PowerShell Administration

- Hardware inventory collection
- Network adapter inspection
- IP address configuration
- Windows service verification
- Active Directory diagnostics
- DNS administration
- Domain controller health checks
- Active Directory organisational unit management
- Active Directory user and group administration
- Employee account attribute verification
- Security group membership verification
- Account security configuration validation
- Secure credential collection
- Workstation domain joining
- Computer object verification
- Secure channel verification
- Employee identity verification
- Security token inspection
- Administrative privilege testing

### IT Support and Documentation

- Incident identification
- System information collection
- Root cause investigation
- Technical troubleshooting
- Authentication troubleshooting
- Workstation deployment troubleshooting
- Resolution verification
- Incident ticket documentation
- Service request documentation
- Employee onboarding
- Service request closure
- Evidence collection
- Technical communication
- Documentation of unresolved limitations

### Security Administration

- Least-privilege access validation
- Standard domain user administration
- Administrative access restrictions
- Secure credential handling
- Security group membership verification
- User Account Control verification
- Workstation trust relationship verification
- Security-conscious infrastructure configuration
- Network isolation
- Post-configuration security validation

## Security Principles

The lab follows security-conscious configuration
and administration practices.

- Private lab network isolation.
- Least-privilege access management.
- Separation of administrative and employee accounts.
- Departmental security group membership.
- Secure dynamic DNS updates.
- Fictional employee identities.
- Mandatory first-login password changes.
- Protection of administrative credentials.
- Standard user workstation sessions.
- Employee security token verification.
- Administrative access restriction verification.
- User Account Control credential protection.
- Computer object separation through organisational units.
- Accidental deletion protection for organisational units.
- Configuration change verification.
- Virtual machine snapshots before major changes.
- Documentation of known security and technical limitations.

Passwords, recovery credentials and other sensitive
information are not included in public documentation.

## Lessons Learned

- Infrastructure deployment requires structured
  pre-configuration and post-configuration validation.

- DNS functionality is essential for reliable
  Active Directory domain integration.

- Successful domain authentication does not
  automatically confirm appropriate access privileges.

- Employee account provisioning should include
  workstation authentication and security validation.

- Active Directory group membership should be
  verified both in the directory and in the
  employee's active security token.

- An access denied result can represent a successful
  security test when the operation is intentionally
  restricted.

- Administrative privileges should not be granted
  to standard employee accounts without a valid
  operational requirement.

- Departmental security groups provide a foundation
  for access management but require resource
  permissions to enforce departmental access.

- Technical documentation should distinguish
  confirmed root causes from suspected causes.

- Recovery snapshots support controlled lab
  troubleshooting but do not replace backups.

- Service requests should be closed only after
  the requested configuration and validation
  activities have been completed.

## Project Documentation

| Resource | Description |
|---|---|
| [Lab Environment](01-lab-setup/environment.md) | Infrastructure and technical configuration |
| [Active Directory Administration](02-active-directory/README.md) | Organisational units, security groups, employee accounts and domain integration |
| [Support Tickets](04-support-tickets/) | Incident investigation and resolution |
| [Employee Onboarding](04-support-tickets/REQ-001-employee-onboarding.md) | Completed employee provisioning and authentication validation |
| [Workstation Domain Join Incident](04-support-tickets/INC-006-workstation-domain-join-issue.md) | Domain join troubleshooting and resolution |
| [PowerShell](05-powershell/) | Administration and troubleshooting commands |
| [Host Hardware Assessment](05-powershell/host-hardware-assessment.md) | Host machine resource assessment |
| [Screenshots](07-screenshots/) | Supporting technical evidence |

## Learning Objectives

- Develop practical Level 1 IT support skills.
- Understand enterprise identity and access management.
- Apply structured troubleshooting methodologies.
- Practise Windows Server and endpoint administration.
- Understand enterprise networking and DNS.
- Apply cybersecurity and least-privilege principles.
- Understand employee account lifecycle management.
- Practise workstation domain integration.
- Understand Active Directory trust relationships.
- Practise group-based resource access management.
- Configure enterprise file and folder permissions.
- Understand centralised Group Policy management.
- Investigate and escalate security events.
- Develop PowerShell administration skills.
- Maintain accurate technical documentation.
- Communicate technical solutions clearly.

## Next Steps

The core infrastructure, Active Directory,
employee provisioning, workstation deployment
and employee authentication validation have
been completed.

The next practical milestone is Phase 5 -
File Services and Access Management.

### Planned Departmental Folder Structure

```text
Departmental Shares
├── IT
├── HR
└── Finance
```

### Planned Departmental Access Model

| Employee | IT Folder | HR Folder | Finance Folder |
|---|---|---|---|
| James Miller | Allowed | Denied | Denied |
| Sarah Wilson | Denied | Allowed | Denied |
| Michael Brown | Denied | Denied | Allowed |

The departmental access model represents the
planned configuration for the next project phase.

These permissions have not yet been implemented
or validated.

Administrative and system access will be retained
as required for authorised management.

### Planned File Services Architecture

```mermaid
flowchart TD
    A["DC01 - Planned File Services"]
    B["IT Share"]
    C["HR Share"]
    D["Finance Share"]
    E["CORP - SG-IT"]
    F["CORP - SG-HR"]
    G["CORP - SG-Finance"]
    H["James Miller"]
    I["Sarah Wilson"]
    J["Michael Brown"]

    A --> B
    A --> C
    A --> D
    H --> E
    I --> F
    J --> G
    E --> B
    F --> C
    G --> D
```

The diagram represents the intended group-based
departmental access configuration.

### File Services and Access Management

1. Verify file services availability on DC01.
2. Create departmental shared folders.
3. Configure SMB file sharing.
4. Configure share permissions.
5. Configure NTFS permissions.
6. Assign permissions using Active Directory security groups.
7. Verify authorised departmental access.
8. Verify unauthorised departmental access restrictions.
9. Test employee file creation and modification.
10. Configure network drive mapping.
11. Simulate shared folder access troubleshooting.
12. Document INC-005.
13. Document configuration and supporting evidence.
14. Create a file services baseline snapshot.

Access validation will be performed from PC01
using each employee's standard domain account.

Following file services configuration, the project
will progress to Group Policy administration,
additional IT support scenarios and endpoint
security monitoring.

## Author

**Nischal Shrestha**

- Master's in Information Technology (Cybersecurity)
- Macquarie University, Australia
- Previous professional software engineering experience
- Interested in IT Support, Systems Administration,
  Networking and Cybersecurity

## Disclaimer

This is a personal hands-on learning project conducted
in a private virtual environment.

Infrastructure incidents documented during deployment
represent actual technical issues encountered in the lab.

Employee identities, business processes and planned
enterprise support scenarios are fictional and intended
for educational purposes.

This project represents practical home lab experience,
not production enterprise administration experience.

All configurations and troubleshooting activities are
performed for educational and professional development
purposes.
