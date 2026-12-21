
# Enterprise IT Support & Security Home Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Platform](https://img.shields.io/badge/Platform-VMware-orange)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Deployed-green)
![DNS](https://img.shields.io/badge/DNS-Health%20Check%20Passed-green)
![IAM](https://img.shields.io/badge/IAM-Configured-green)
![Windows 11](https://img.shields.io/badge/Windows%2011-Domain%20Joined-green)
![Secure Channel](https://img.shields.io/badge/Secure%20Channel-Verified-green)
![Least Privilege](https://img.shields.io/badge/Least%20Privilege-Validated-green)
![File Services](https://img.shields.io/badge/File%20Services-Planned-lightgrey)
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

**In Progress — Core infrastructure, Active Directory,
DNS, employee provisioning and workstation domain
integration completed.**

The domain controller is operational, essential domain
services are running, and DNS health checks have passed.

Departmental organisational units, security groups and
three fictional employee accounts have been configured
and verified.

The Windows 11 Enterprise workstation has been
successfully deployed and joined to the Active
Directory domain.

Domain membership, secure channel functionality,
domain controller discovery and computer organisational
unit placement have been verified.

Employee authentication, departmental security group
membership, administrative access restrictions and
least-privilege enforcement have been validated
for the IT employee account.

Authentication testing for the HR and Finance
employees remains pending.

The next major stage focuses on departmental shared
folders, SMB permissions, NTFS permissions and
role-based resource access.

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
    I["Security Groups"]
    J["Employee Accounts"]
    K["Domain: corp.example.test"]
    L["Standard Domain User Session"]
    M["Departmental File Shares - Planned"]

    A --> B
    B --> C
    C --> D
    C --> E
    D --> F
    D --> G
    F --> H
    F --> I
    F --> J
    F --> K
    E -. Domain Membership .-> K
    J --> L
    L --> E
    D -.-> M
```

Both virtual machines operate within an isolated
VMware host-only network without configured
internet access.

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
- Employee accounts retain standard domain user privileges.
- No unexpected privileged group memberships were observed.
- Administrative credentials are protected.

### Group Membership Verification

| Employee | Verified Group Membership |
|---|---|
| James Miller | Domain Users, SG-IT |
| Sarah Wilson | Domain Users, SG-HR |
| Michael Brown | Domain Users, SG-Finance |

Employee group memberships were verified using
Active Directory PowerShell commands.

James Miller's departmental security group
membership was subsequently verified from
his workstation session.

### Employee Authentication Status

| Employee | Account Provisioning | Domain Authentication | Least-Privilege Testing |
|---|---|---|---|
| James Miller | Completed | Passed | Passed |
| Sarah Wilson | Completed | Pending | Pending |
| Michael Brown | Completed | Pending | Pending |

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

| Validation Check | Result |
|---|---|
| Domain membership | Passed |
| PartOfDomain | True |
| Secure channel | Healthy |
| Domain controller discovery | Passed |
| Domain controller IP | 192.168.50.10 |
| Computer OU placement | Passed |

The domain join troubleshooting process is
documented in
[INC-006 - Workstation Domain Join Issue](04-support-tickets/INC-006-workstation-domain-join-issue.md).

## Employee Authentication and Least-Privilege Validation

James Miller successfully authenticated on PC01
using his Active Directory domain account.

### Employee Session

| Component | Configuration |
|---|---|
| Employee | James Miller |
| Department | IT |
| Domain Username | CORP\james.miller |
| Workstation | PC01 |
| Security Group | CORP\SG-IT |
| Account Type | Standard Domain User |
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

The current employee session did not possess
active administrator privileges.

### Restricted Administrative Access

```powershell
net session
```

Result:

```text
System error 5 has occurred.

Access is denied.
```

The administrative command was denied as expected.

### User Account Control Verification

An attempt was made to launch Windows PowerShell
with administrative privileges.

Windows User Account Control displayed a credential
prompt requiring an authorised administrator
username and password.

The elevation request was cancelled without
providing administrator credentials.

### Security Validation Summary

| Security Test | Expected Result | Actual Result |
|---|---|---|
| Employee authentication | Successful | Passed |
| Departmental group membership | SG-IT present | Passed |
| Administrator privilege check | False | Passed |
| Administrative command | Access denied | Passed |
| UAC elevation request | Administrator credentials required | Passed |

These results demonstrate successful domain
authentication and least-privilege enforcement
for the tested employee account.

Departmental file and folder access permissions
will be configured and tested separately.

## Project Roadmap

### Phase 1 — Infrastructure Deployment

- [x] Project planning and technology selection
- [x] Host hardware assessment
- [x] Virtual machine resource allocation
- [x] Windows Server 2022 installation
- [x] Virtual machine boot troubleshooting
- [x] VMware Tools installation and troubleshooting
- [x] Private virtual network configuration
- [x] Static IPv4 configuration

### Phase 2 — Active Directory and DNS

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

### Phase 3 — Identity and Access Management

- [x] Organisational unit creation
- [x] Departmental security group creation
- [x] Employee account provisioning
- [x] Department attribute configuration
- [x] Departmental security group membership
- [x] First-login password change configuration
- [x] Group membership privilege verification
- [x] Employee account security validation
- [x] Employee provisioning baseline snapshot

### Phase 4 — Workstation Deployment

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
- [x] IT employee domain authentication
- [x] Employee security group verification
- [x] Standard user privilege verification
- [x] Administrative access restriction verification
- [x] UAC credential protection verification
- [x] Workstation baseline snapshot
- [ ] HR employee domain authentication
- [ ] Finance employee domain authentication
- [ ] Complete first-login password change validation

### Phase 5 — File Services and Access Management

- [ ] Departmental shared folder creation
- [ ] SMB share configuration
- [ ] Share permissions configuration
- [ ] NTFS permissions configuration
- [ ] Department-based resource access configuration
- [ ] Authorised access verification
- [ ] Unauthorised access verification
- [ ] Network drive mapping
- [ ] Shared folder access troubleshooting
- [ ] File services baseline snapshot

### Phase 6 — Group Policy and IT Support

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

### Phase 7 — Endpoint Security and Monitoring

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
| [REQ-001](04-support-tickets/REQ-001-employee-onboarding.md) | New employee onboarding | Provisioned - IT User Login Validated |
| INC-003 | Employee password reset | Planned |
| INC-004 | Locked Active Directory account | Planned |
| INC-005 | Shared folder access issue | Planned |
| SEC-001 | Failed login investigation | Planned |
| REQ-002 | Employee offboarding | Planned |

### Incident Summary

#### INC-000 — Virtual Machine Boot Failure

The virtual machine failed to boot because an
incorrect Windows Server Languages and Optional
Features ISO was attached.

The issue was resolved by replacing the incorrect
ISO with bootable Windows Server 2022 installation
media.

Successful operating system installation confirmed
the resolution.

#### INC-002 — DNS Resolution Timeouts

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

#### INC-006 — Workstation Domain Join Issue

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

#### REQ-001 — New Employee Onboarding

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
- IT employee domain authentication.
- Workstation security group verification.
- Least-privilege access verification.
- Administrative access restriction verification.
- UAC credential protection verification.

All three employee accounts have been provisioned.

James Miller successfully authenticated on PC01
and completed least-privilege access testing.

Authentication testing for Sarah Wilson and
Michael Brown remains pending.

The service request will be closed after the
remaining employee authentication and first-login
password change validations are completed.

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
| HR employee authentication | Pending |
| Finance employee authentication | Pending |
| First-login password change validation for all employees | Pending |
| Department-based resource access | Pending |
| Employee offboarding | Pending |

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
| Employee security group verification | Passed |
| Standard user privilege verification | Passed |
| Restricted administrative access | Passed |
| UAC credential protection | Passed |
| Workstation baseline snapshot | Completed |
| Shared folder access | Pending |
| NTFS permissions | Pending |
| Group Policy application | Pending |
| Endpoint security verification | Pending |

### Known Limitations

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

Additional environmental limitations include:

- A single domain controller without redundancy.
- An isolated host-only network without configured
  internet access.
- A single employee workstation.
- Departmental resource permissions not yet configured.
- Group Policy configuration not yet completed.
- Endpoint security auditing not yet completed.

These limitations reflect the current development
stage of the personal lab environment.

## Virtual Machine Recovery Snapshots

Snapshots are created before major infrastructure
and security configuration changes to provide
controlled recovery points.

| Virtual Machine | Snapshot Name | Purpose |
|---|---|---|
| DC01 | Pre-Active-Directory | Recovery before Active Directory deployment |
| DC01 | DC01-AD-DNS-Baseline | Validated Active Directory and DNS configuration |
| DC01 | DC01-AD-User-Provisioning-Complete | Completed employee provisioning |
| PC01 | PC01-Domain-Joined-Baseline | Validated workstation domain integration |

The workstation baseline snapshot includes:

- Successful domain membership.
- Healthy secure channel.
- Domain controller discovery.
- Computer organisational unit placement.
- IT employee authentication.
- Departmental security group verification.
- Least-privilege access verification.
- Administrative access restriction verification.
- UAC credential protection verification.

Snapshots provide lab recovery points but do not
replace independent system backups.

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
| Test-NetConnection | TCP port connectivity verification |
| Get-DnsClientServerAddress | DNS client configuration inspection |
| Get-DnsServerZone | DNS zone inspection |
| Get-DnsServerResourceRecord | DNS resource record verification |
| Resolve-DnsName | DNS record resolution |
| nslookup | DNS troubleshooting |
| dcdiag /test:dns | Domain controller DNS health checks |

### Active Directory Commands

| Command | Purpose |
|---|---|
| Get-ADDomain | Active Directory domain verification |
| Get-ADDomainController | Domain controller verification |
| New-ADOrganizationalUnit | Organisational unit creation |
| Get-ADOrganizationalUnit | Organisational unit verification |
| New-ADGroup | Security group creation |
| Set-ADGroup | Security group configuration |
| Get-ADGroup | Security group inspection |
| New-ADUser | Employee account provisioning |
| Set-ADUser | Employee account configuration |
| Get-ADUser | Employee account inspection |
| Add-ADGroupMember | Security group membership assignment |
| Get-ADGroupMember | Security group membership verification |
| Get-ADPrincipalGroupMembership | Employee group membership verification |
| Read-Host -AsSecureString | Secure password input |
| Get-ADComputer | Computer object verification |

### Workstation and Authentication Commands

| Command | Purpose |
|---|---|
| Get-Credential | Secure credential collection |
| Add-Computer | Active Directory domain joining |
| Restart-Computer | Apply workstation configuration changes |
| Get-CimInstance | Computer system and domain information |
| Test-ComputerSecureChannel | Domain trust relationship verification |
| nltest /dsgetdc | Domain controller discovery |
| whoami | Current user identity verification |
| whoami /groups | Current security group membership |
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

### Employee Security Group Verification

![Employee security group verification](07-screenshots/74-employee-security-group-verification.png)

### Workstation Baseline Snapshot

![Workstation baseline snapshot](07-screenshots/78-pc01-domain-joined-baseline-snapshot.png)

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
- Least-privilege group membership verification
- Employee domain authentication
- Computer organisational unit assignment
- Domain trust relationship verification
- Employee security token verification
- Administrative privilege validation
- User Account Control verification
- Employee onboarding documentation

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
- Administrative access restriction verification.
- User Account Control credential protection.
- Computer object separation through organisational units.
- Configuration change verification.
- Virtual machine snapshots before major changes.
- Documentation of known security and technical limitations.

Passwords, recovery credentials and other sensitive
information are not included in public documentation.

## Project Documentation

| Resource | Description |
|---|---|
| [Lab Environment](01-lab-setup/environment.md) | Infrastructure and technical configuration |
| [Active Directory Administration](02-active-directory/README.md) | Organisational units, security groups, employee accounts and domain integration |
| [Support Tickets](04-support-tickets/) | Incident investigation and resolution |
| [Employee Onboarding](04-support-tickets/REQ-001-employee-onboarding.md) | Employee provisioning and authentication validation |
| [Workstation Domain Join Incident](04-support-tickets/INC-006-workstation-domain-join-issue.md) | Domain join troubleshooting and resolution |
| [PowerShell](05-powershell/) | Administration and troubleshooting commands |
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

The core infrastructure and workstation domain
integration have been completed.

The next practical milestone is the completion
of employee authentication validation followed
by departmental file services configuration.

### Employee Authentication

1. Validate Sarah Wilson's domain authentication.
2. Verify HR departmental security group membership.
3. Validate Michael Brown's domain authentication.
4. Verify Finance departmental security group membership.
5. Complete first-login password change validation.
6. Complete and close REQ-001.

### File Services and Access Management

1. Create departmental shared folders on DC01.
2. Configure SMB file sharing.
3. Configure share permissions.
4. Configure NTFS permissions.
5. Assign permissions using Active Directory security groups.
6. Verify authorised departmental access.
7. Verify unauthorised departmental access restrictions.
8. Configure network drive mapping.
9. Simulate shared folder access troubleshooting.
10. Document findings and supporting evidence.
11. Create a file services baseline snapshot.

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
