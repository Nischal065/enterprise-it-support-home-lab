# Enterprise IT Support & Security Home Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Platform](https://img.shields.io/badge/Platform-VMware-orange)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Deployed-green)
![DNS](https://img.shields.io/badge/DNS-Health%20Check%20Passed-green)
![IAM](https://img.shields.io/badge/IAM-Configured-green)
![Windows 11](https://img.shields.io/badge/Windows%2011-Planned-lightgrey)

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

## Project Status

**In Progress — Active Directory, DNS and employee provisioning completed.**

The domain controller is operational, essential domain
services are running, and DNS health checks have passed.

Departmental organisational units, security groups and
three fictional employee accounts have been configured
and verified.

The next stage focuses on Windows 11 workstation
deployment, domain joining, employee authentication
and first-login password change validation.

## Technologies

| Technology | Purpose | Status |
|---|---|---|
| VMware Workstation Pro | Virtualisation | Configured |
| Windows Server 2022 | Server administration | Deployed |
| Windows 11 Enterprise | Employee workstation | Planned |
| Active Directory | Identity and access management | Deployed |
| DNS | Network name resolution | Configured |
| PowerShell | Administration and troubleshooting | In use |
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
    E["PC01 - Windows 11 Enterprise<br/>192.168.50.20 - Planned"]
    F["Active Directory Domain Services"]
    G["DNS Server"]
    H["Organisational Units"]
    I["Security Groups"]
    J["Employee Accounts"]

    A --> B
    B --> C
    C --> D
    C -.-> E
    D --> F
    D --> G
    F --> H
    F --> I
    F --> J
```

## Environment Summary

| Component | Configuration |
|---|---|
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Domain Controller | DC01 |
| Server Operating System | Windows Server 2022 Standard Evaluation |
| Domain Functional Level | Windows Server 2016 |
| Domain Controller IP | 192.168.50.10 |
| Employee Workstation | PC01 - Planned |
| Workstation IP | 192.168.50.20 - Planned |
| Network | VMnet2 - Host-only |
| Subnet | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| DNS Server | 192.168.50.10 |
| VMware DHCP | Disabled |
| IPv6 Protocol | Enabled |
| VMware Tools | Installed and running |
| Hypervisor | VMware Workstation Pro |

Detailed configuration is available in
[Lab Environment](01-lab-setup/environment.md).

## Identity and Access Management

### Organisational Unit Structure

```text
corp.example.test
└── CORP
    ├── Computers
    ├── Groups
    └── Users
        ├── Finance
        ├── HR
        └── IT
```

The organisational unit structure separates employee
accounts, security groups and workstation objects to
support structured administration and future Group
Policy deployment.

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

### Group Membership Verification

| Employee | Verified Group Membership |
|---|---|
| James Miller | Domain Users, SG-IT |
| Sarah Wilson | Domain Users, SG-HR |
| Michael Brown | Domain Users, SG-Finance |

Employee group memberships were verified using
Active Directory PowerShell commands.

Employee authentication and first-login password
changes will be tested after workstation deployment.

Detailed documentation is available in
[Active Directory Administration](02-active-directory/README.md).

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

### Phase 3 — Identity and Access Management

- [x] Organisational unit creation
- [x] Departmental security group creation
- [x] Employee account provisioning
- [x] Department attribute configuration
- [x] Departmental security group membership
- [x] First-login password change configuration
- [x] Group membership privilege verification
- [ ] Employee authentication testing
- [ ] First-login password change validation
- [ ] Password reset
- [ ] Account unlocking
- [ ] Employee offboarding

### Phase 4 — Endpoint Administration

- [ ] Windows 11 Enterprise installation
- [ ] VMware Tools installation on workstation
- [ ] Workstation hostname configuration
- [ ] Workstation network configuration
- [ ] Server and workstation connectivity verification
- [ ] Active Directory domain joining
- [ ] Workstation organisational unit assignment
- [ ] Domain user authentication
- [ ] Shared folder configuration
- [ ] Share permissions configuration
- [ ] NTFS permissions configuration
- [ ] Department-based resource access testing
- [ ] Group Policy configuration
- [ ] Group Policy verification

### Phase 5 — Security and IT Support

- [ ] Failed login investigation
- [ ] Windows Event Viewer analysis
- [ ] Microsoft Defender verification
- [ ] Windows Firewall verification
- [ ] Simulated help desk incidents
- [ ] Security incident documentation
- [ ] PowerShell administration scripts
- [ ] Knowledge base documentation
- [ ] Final project validation

## Support Ticket Portfolio

### Actual Lab Incidents

These incidents occurred during the deployment and
configuration of the virtual lab environment.

| Ticket | Incident | Status |
|---|---|---|
| INC-000 | Virtual machine boot failure | Resolved |
| INC-001 | VMware clipboard integration failure | Resolved |
| INC-002 | DNS resolution timeouts | Mitigated |

### Enterprise Support Scenarios

These scenarios simulate common employee support
requests and security incidents.

| Ticket | Scenario | Status |
|---|---|---|
| REQ-001 | New employee onboarding | Provisioned - Pending Login Validation |
| INC-003 | Employee password reset | Planned |
| INC-004 | Locked Active Directory account | Planned |
| INC-005 | Shared folder access issue | Planned |
| INC-006 | Workstation domain joining issue | Planned |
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

#### INC-001 — VMware Clipboard Integration Failure

Clipboard integration between the physical host
and the virtual machine was unavailable.

Investigation identified that VMware Tools was
not installed.

The automatic VMware Tools installation option
also failed to retrieve the required component.

VMware Tools was installed manually, and the
VMTools service was verified as running.

Clipboard functionality was restored.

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

Employee authentication and password change
validation remain pending until PC01 is deployed
and joined to the domain.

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
| Employee authentication | Pending |
| First-login password change validation | Pending |
| Department-based resource access | Pending |
| Employee offboarding | Pending |

### Endpoint Validation

| Validation Test | Result |
|---|---|
| Windows 11 deployment | Pending |
| Workstation network configuration | Pending |
| Workstation domain joining | Pending |
| Domain user authentication | Pending |
| Shared folder access | Pending |
| NTFS permissions | Pending |
| Group Policy application | Pending |
| Endpoint security verification | Pending |

### Known Limitation

Default nslookup queries may experience delays
associated with DNS suffix searching.

Absolute DNS queries and queries using the
-nosearch option completed without observed
timeouts.

The exact cause of all delays has not been
confirmed.

Essential Active Directory DNS records were
verified, and domain controller DNS health
checks passed.

Further details are documented in INC-002.

## PowerShell Administration

PowerShell is used throughout the project for
system configuration, administration, troubleshooting
and post-change verification.

| Command | Purpose |
|---|---|
| Get-ComputerInfo | Operating system and system information |
| Get-NetAdapter | Network adapter inspection |
| Get-NetIPConfiguration | Network configuration inspection |
| ipconfig /all | Detailed TCP/IP configuration |
| Get-Service | Windows service verification |
| Get-ADDomain | Active Directory domain verification |
| Get-ADDomainController | Domain controller verification |
| Get-DnsClientServerAddress | DNS client configuration inspection |
| Get-DnsServerZone | DNS zone inspection |
| Get-DnsServerResourceRecord | DNS resource record verification |
| Resolve-DnsName | DNS record resolution |
| nslookup | DNS troubleshooting |
| dcdiag /test:dns | Domain controller DNS health checks |
| Get-ADOrganizationalUnit | Organisational unit verification |
| Get-ADGroup | Active Directory security group inspection |
| Get-ADUser | Employee account inspection |
| Get-ADGroupMember | Security group membership verification |
| Get-ADPrincipalGroupMembership | Employee group membership verification |

## Practical Skills Demonstrated

### Systems Administration

- Windows Server installation and configuration
- VMware virtual machine administration
- Virtual machine resource allocation
- UEFI boot troubleshooting
- Installation media verification
- VMware Tools installation and troubleshooting
- Windows service management
- Active Directory deployment
- Domain controller configuration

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

### IT Support and Documentation

- Incident identification
- System information collection
- Root cause investigation
- Technical troubleshooting
- Resolution verification
- Incident ticket documentation
- Service request documentation
- Evidence collection
- Technical communication
- Documentation of unresolved limitations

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
- Configuration change verification.
- Virtual machine snapshots before major changes.
- Documentation of known security and technical limitations.

Passwords, recovery credentials and other sensitive
information are not included in public documentation.

## Project Documentation

| Resource | Description |
|---|---|
| [Lab Environment](01-lab-setup/environment.md) | Infrastructure and technical configuration |
| [Active Directory Administration](02-active-directory/README.md) | Organisational units, security groups and employee accounts |
| [Support Tickets](04-support-tickets/) | Incident investigation and resolution |
| [Employee Onboarding](04-support-tickets/REQ-001-employee-onboarding.md) | Employee provisioning service request |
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
- Practise group-based resource access management.
- Investigate and escalate security events.
- Develop PowerShell administration skills.
- Maintain accurate technical documentation.
- Communicate technical solutions clearly.

## Next Steps

The next practical milestone is the deployment of
the Windows 11 Enterprise employee workstation.

The upcoming activities include:

1. Install Windows 11 Enterprise.
2. Configure the workstation hostname as PC01.
3. Install VMware Tools.
4. Connect PC01 to the VMnet2 host-only network.
5. Configure the static IPv4 address 192.168.50.20.
6. Configure DC01 as the workstation DNS server.
7. Verify network connectivity and DNS resolution.
8. Join PC01 to corp.example.test.
9. Move PC01 to the CORP Computers organisational unit.
10. Test employee domain authentication.
11. Verify mandatory first-login password changes.
12. Complete employee onboarding validation.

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
