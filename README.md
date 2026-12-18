# Enterprise IT Support & Security Home Lab

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Platform](https://img.shields.io/badge/Platform-VMware-orange)
![Windows Server](https://img.shields.io/badge/Windows%20Server-2022-blue)
![Active Directory](https://img.shields.io/badge/Active%20Directory-Deployed-green)
![DNS](https://img.shields.io/badge/DNS-Health%20Check%20Passed-green)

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

**In Progress — Active Directory and DNS deployed.**

The domain controller is operational, essential domain
services are running, and DNS health checks have passed.

The next stage focuses on employee account provisioning,
security groups and workstation deployment.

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

    A --> B
    B --> C
    C --> D
    C --> E
    D --> F
    D --> G
```

## Environment Summary

| Component | Configuration |
|---|---|
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.50.10 |
| Employee Workstation | PC01 - Planned |
| Workstation IP | 192.168.50.20 - Planned |
| Network | VMnet2 - Host-only |
| Subnet | 192.168.50.0/24 |
| DNS Server | 192.168.50.10 |
| Hypervisor | VMware Workstation Pro |

Detailed configuration is available in
[Lab Environment](01-lab-setup/environment.md).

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

- [ ] Organisational unit creation
- [ ] Security group creation
- [ ] Employee account provisioning
- [ ] Department-based access management
- [ ] Password reset
- [ ] Account unlocking
- [ ] Employee offboarding

### Phase 4 — Endpoint Administration

- [ ] Windows 11 Enterprise installation
- [ ] Workstation network configuration
- [ ] Active Directory domain joining
- [ ] Domain user authentication
- [ ] Shared folder configuration
- [ ] NTFS permissions
- [ ] Group Policy configuration
- [ ] Group Policy verification

### Phase 5 — Security and IT Support

- [ ] Failed login investigation
- [ ] Windows Event Viewer analysis
- [ ] Microsoft Defender verification
- [ ] Windows Firewall verification
- [ ] Simulated help desk incidents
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

### Planned Enterprise Support Scenarios

These scenarios will simulate common employee
support requests and security incidents.

| Ticket | Scenario | Status |
|---|---|---|
| REQ-001 | New employee onboarding | Planned |
| INC-003 | Employee password reset | Planned |
| INC-004 | Locked Active Directory account | Planned |
| INC-005 | Shared folder access issue | Planned |
| INC-006 | Workstation domain joining issue | Planned |
| SEC-001 | Failed login investigation | Planned |
| REQ-002 | Employee offboarding | Planned |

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

| Validation Test | Result |
|---|---|
| Windows Server deployment | Passed |
| Static IPv4 configuration | Passed |
| Active Directory deployment | Passed |
| Global Catalog verification | Passed |
| Essential domain services | Running |
| DNS forward resolution | Passed with known limitation |
| DNS reverse resolution | Passed |
| LDAP SRV record verification | Passed |
| Domain controller connectivity | Passed |
| Domain controller DNS health | Passed |
| Domain DNS health | Passed |

### Known Limitation

Default nslookup queries may experience delays associated
with DNS suffix searching. Absolute DNS queries and
queries using the -nosearch option completed without
observed timeouts.

The exact cause of all delays has not been confirmed.

Essential Active Directory DNS records were verified,
and domain controller DNS health checks passed.

Further details are documented in INC-002.

## Practical Skills Demonstrated

### Systems Administration

- Windows Server installation and configuration
- VMware virtual machine administration
- Windows service management
- Active Directory deployment
- Domain controller configuration

### Networking

- TCP/IP configuration
- Static IPv4 addressing
- Private virtual networking
- DNS forward and reverse lookup
- DNS A, PTR and SRV records
- Structured network troubleshooting

### PowerShell Administration

- Hardware inventory collection
- Network adapter inspection
- IP address configuration
- Windows service verification
- Active Directory diagnostics
- DNS administration
- Domain controller health checks

### IT Support and Documentation

- Incident identification
- Root cause investigation
- Technical troubleshooting
- Resolution verification
- Incident ticket documentation
- Evidence collection
- Technical communication

## Security Principles

- Private lab network isolation
- Least-privilege access management
- Secure dynamic DNS updates
- Fictional employee identities
- Protection of administrative credentials
- Configuration change verification
- Virtual machine snapshots before major changes
- Documentation of known security and technical limitations

## Project Documentation

| Resource | Description |
|---|---|
| [Lab Environment](01-lab-setup/environment.md) | Infrastructure and technical configuration |
| [Support Tickets](01-lab-setup/04-support-tickets/) | Incident investigation and resolution |
| [PowerShell](05-powershell/) | Administration and troubleshooting commands |
| [Screenshots](07-screenshots/) | Supporting technical evidence |

## Learning Objectives

- Develop practical Level 1 IT support skills.
- Understand enterprise identity and access management.
- Apply structured troubleshooting methodologies.
- Practise Windows Server and endpoint administration.
- Understand enterprise networking and DNS.
- Apply cybersecurity and least-privilege principles.
- Investigate and escalate security events.
- Maintain accurate technical documentation.
- Communicate technical solutions clearly.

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
