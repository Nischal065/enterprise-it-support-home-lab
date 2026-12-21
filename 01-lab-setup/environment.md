
# Lab Environment

## Objective

Design and deploy an isolated enterprise IT support
environment to develop practical skills in Windows
Server administration, Active Directory, networking,
endpoint management, identity and access management,
and technical troubleshooting.

## Current Environment Status

**Operational - Infrastructure, Active Directory,
workstation deployment and employee authentication
completed.**

Both virtual machines are operational within the
private lab network.

All three fictional employee accounts have completed
the planned domain authentication and least-privilege
validation tests.

The next practical milestone is departmental file
services and role-based resource access management.

## Host Machine

| Component | Specification |
|---|---|
| Operating System | Windows |
| Processor | Intel Core i7-13620H (13th Gen) |
| Physical CPU Cores | 10 |
| Logical Processors | 16 |
| Physical RAM | 31.71 GB |
| Available Disk Storage at Assessment | 547.37 GB |
| Hypervisor | VMware Workstation Pro |

## Hardware Assessment

Host hardware specifications were collected using
Windows PowerShell before allocating virtual machine
resources.

The assessment confirmed that the host has sufficient
CPU, memory and storage resources to support two
virtual machines simultaneously.

Detailed hardware assessment information is available
in the PowerShell documentation directory.

## Virtual Machine Configuration

| Configuration | Domain Controller | Workstation |
|---|---|---|
| Hostname | DC01 | PC01 |
| Operating System | Windows Server 2022 Standard Evaluation | Windows 11 Enterprise Evaluation |
| Virtual CPUs | 4 | 4 |
| RAM | 8 GB | 8 GB |
| Virtual Disk | 80 GB | 80 GB |
| IP Address | 192.168.50.10 | 192.168.50.20 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| DNS Server | 192.168.50.10 | 192.168.50.10 |
| Default Gateway | None | None |
| Network Adapter | VMnet2 | VMnet2 |
| VMware Tools | Installed | Installed |
| Deployment Status | Operational | Operational |

Both virtual machines have been successfully deployed
and configured within the isolated lab network.

### Virtual Resource Allocation

| Resource | Total Allocated |
|---|---|
| Virtual Machines | 2 |
| Virtual CPUs | 8 |
| Virtual RAM | 16 GB |
| Configured Virtual Disk Capacity | 160 GB |

Virtual machine resources were allocated to balance
lab performance with physical host resource availability.

## Workstation Security Configuration

| Component | Configuration |
|---|---|
| Firmware | UEFI |
| Secure Boot | Enabled |
| TPM | Enabled |
| Virtual Disk Controller | NVMe |
| Domain Membership | Joined |
| Secure Channel | Healthy |
| Employee Account Type | Standard Domain User |
| Administrative Privileges | Restricted |
| First-Login Password Changes | Completed |
| Administrative Elevation | Administrator Credentials Required |
| Employee Authentication | Completed |

Administrative elevation credential protection was
specifically tested using the IT employee account.

Standard user privileges and restricted administrative
command execution were tested for all three employees.

## Network Configuration

| Component | Configuration |
|---|---|
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Network Address | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| VMware DHCP | Disabled |
| IP Assignment | Static |
| Internet Access | Not configured |
| IPv6 Protocol | Enabled |

The host-only network provides a private environment
for communication between the domain controller,
workstation and host machine without directly exposing
the virtual machines to the external network.

### IP Address Allocation

| Device | IPv4 Address | Purpose |
|---|---|---|
| DC01 | 192.168.50.10 | Domain controller and DNS server |
| PC01 | 192.168.50.20 | Domain-joined employee workstation |

Both virtual machines use DC01 as their configured
IPv4 DNS server.

## Network Architecture

```mermaid
flowchart TD
    A["Host Laptop - VMware Workstation Pro"]
    B["VMnet2 - Host-only Network<br/>192.168.50.0/24"]
    C["DC01 - Windows Server 2022<br/>192.168.50.10"]
    D["PC01 - Windows 11 Enterprise<br/>192.168.50.20"]
    E["Active Directory and DNS"]
    F["Domain: corp.example.test"]
    G["James Miller - IT"]
    H["Sarah Wilson - HR"]
    I["Michael Brown - Finance"]

    A --- B
    B --- C
    B --- D
    C --- E
    E --- F
    D -. Domain Membership .-> F
    G --> D
    H --> D
    I --> D
```

The workstation provides a shared testing platform
for the three fictional departmental employee accounts.

Each employee authenticates separately using their
assigned Active Directory credentials.

## Active Directory Configuration

| Component | Configuration |
|---|---|
| Domain Controller | DC01 |
| Fully Qualified Domain Name | DC01.corp.example.test |
| Forest Root Domain | corp.example.test |
| NetBIOS Name | CORP |
| Forest Functional Level | Windows Server 2016 |
| Domain Functional Level | Windows Server 2016 |
| Global Catalog | Enabled |
| Static IPv4 Address | 192.168.50.10 |

## Active Directory Organisational Structure

The Active Directory environment uses a custom
organisational unit structure to separate employee
accounts, security groups and computer objects.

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
        ├── IT
        │   └── James Miller
        ├── HR
        │   └── Sarah Wilson
        └── Finance
            └── Michael Brown
```

Accidental deletion protection was configured
during organisational unit creation.

PC01 was moved from the default Computers container
into the custom CORP Computers organisational unit
following successful domain integration.

This structure supports centralised administration
and future targeted Group Policy deployment.

## Departmental Security Groups

| Security Group | Group Scope | Group Type |
|---|---|---|
| SG-IT | Global | Security |
| SG-HR | Global | Security |
| SG-Finance | Global | Security |

Departmental security groups have been created
to support centralised access management and
future role-based resource permissions.

Group memberships were verified during employee
account provisioning and workstation authentication
testing.

Departmental resource permissions will be configured
separately during the file services phase.

## Employee Accounts

| Employee | Username | Department | Security Group |
|---|---|---|---|
| James Miller | james.miller | IT | SG-IT |
| Sarah Wilson | sarah.wilson | HR | SG-HR |
| Michael Brown | michael.brown | Finance | SG-Finance |

All employee accounts have been provisioned as
standard domain users with appropriate departmental
security group memberships.

Temporary passwords and mandatory first-login
password change requirements were configured.

All three employees completed the planned
first-login password change and authentication
validation process.

### Employee Account Status

| Employee | Account Status | Authentication | First-Login Password Change |
|---|---|---|---|
| James Miller | Enabled | Passed | Completed |
| Sarah Wilson | Enabled | Passed | Completed |
| Michael Brown | Enabled | Passed | Completed |

All employee identities are fictional and used
exclusively for educational purposes.

## DNS Configuration

| Component | Configuration |
|---|---|
| Primary DNS Server | 192.168.50.10 |
| Forward Lookup Zone | corp.example.test |
| AD Service Records Zone | _msdcs.corp.example.test |
| Reverse Lookup Zone | 50.168.192.in-addr.arpa |
| Dynamic DNS Updates | Secure |
| DC01 A Record | dc01.corp.example.test |
| DC01 A Record Address | 192.168.50.10 |
| PTR Record Address | 192.168.50.10 |
| PTR Record Target | dc01.corp.example.test |
| LDAP SRV Port | 389 |

Forward and reverse DNS resolution were verified.

Essential Active Directory LDAP SRV records were
validated successfully.

The domain controller passed DNS health checks.

IPv6 protocol support remains enabled, while the
IPv6 loopback DNS server address was removed from
the tested domain controller adapter configuration
during DNS troubleshooting.

## Installed Server Roles

- Active Directory Domain Services (AD DS)
- DNS Server
- File and Storage Services

Departmental SMB file shares and NTFS permissions
have not yet been configured.

## Essential Services

| Service | Purpose | Status at Validation |
|---|---|---|
| NTDS | Active Directory Domain Services | Running |
| DNS | Domain name resolution | Running |
| Netlogon | Domain authentication support | Running |
| KDC | Kerberos authentication | Running |
| VMTools | Virtual machine integration | Running |

Essential domain services were verified during
infrastructure deployment and post-configuration
validation.

## Workstation Domain Integration

| Component | Configuration |
|---|---|
| Workstation | PC01 |
| Domain | corp.example.test |
| NetBIOS Domain | CORP |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.50.10 |
| Domain Membership | Joined |
| Secure Channel | Healthy |
| Organisational Unit | CORP/Computers |
| Deployment Status | Completed |

The Windows 11 workstation was successfully joined
to the Active Directory domain and restarted.

Domain membership, secure channel functionality
and domain controller discovery were verified.

The computer object was subsequently moved from
the default Computers container into the custom
CORP Computers organisational unit.

### Computer Distinguished Name

```text
CN=PC01,OU=Computers,OU=CORP,DC=corp,DC=example,DC=test
```

### Domain Join Incident

An authentication error occurred during the
initial workstation domain join attempt.

The operation succeeded after retrying on PC01
using explicitly specified domain administrator
credentials.

The exact cause of the initial authentication
failure was not conclusively established.

The incident is documented in INC-006.

## Employee Authentication and Access Validation

James Miller, Sarah Wilson and Michael Brown
successfully authenticated on PC01 using their
respective Active Directory domain accounts.

The authentication validation process included:

- Mandatory first-login password changes.
- Workstation identity verification.
- Employee identity verification.
- Domain identity verification.
- Logon server identification.
- Departmental security token inspection.
- Standard user privilege verification.
- Restricted administrative command testing.

### Employee Authentication Results

| Employee | Domain Identity | Department | Result |
|---|---|---|---|
| James Miller | CORP\james.miller | IT | Passed |
| Sarah Wilson | CORP\sarah.wilson | HR | Passed |
| Michael Brown | CORP\michael.brown | Finance | Passed |

### Departmental Security Group Verification

| Employee | Expected Security Group | Result |
|---|---|---|
| James Miller | CORP\SG-IT | Passed |
| Sarah Wilson | CORP\SG-HR | Passed |
| Michael Brown | CORP\SG-Finance | Passed |

The employee security tokens were inspected to
verify appropriate departmental group memberships.

### Administrative Privilege Verification

| Employee | Active Administrator Privileges | Result |
|---|---|---|
| James Miller | False | Passed |
| Sarah Wilson | False | Passed |
| Michael Brown | False | Passed |

The tested employee sessions did not possess
active administrator privileges.

### Restricted Administrative Access

The following administrative command was executed
from each standard employee session:

```powershell
net session
```

Expected and observed result:

```text
System error 5 has occurred.

Access is denied.
```

| Employee | Administrative Access | Validation |
|---|---|---|
| James Miller | Denied | Passed |
| Sarah Wilson | Denied | Passed |
| Michael Brown | Denied | Passed |

These results demonstrate least-privilege
enforcement for the tested administrative operation.

### User Account Control Verification

Windows User Account Control required authorised
administrator credentials when requesting
administrative elevation from James Miller's
standard employee session.

The elevation request was cancelled without
providing administrator credentials.

This specific UAC credential prompt test was
performed using the IT employee account.

### Overall Employee Validation

| Validation | IT | HR | Finance |
|---|---|---|---|
| Account provisioning | Passed | Passed | Passed |
| First-login password change | Passed | Passed | Passed |
| Domain authentication | Passed | Passed | Passed |
| Departmental security group verification | Passed | Passed | Passed |
| Standard user privilege verification | Passed | Passed | Passed |
| Administrative access restriction | Passed | Passed | Passed |

All planned employee onboarding validation
activities have been completed.

Employee onboarding is documented in REQ-001.

Departmental file access permissions remain
outside the completed authentication scope.

## PowerShell Verification

### Domain Controller Verification

The following commands were used to validate the
server configuration and domain services.

```powershell
hostname
ipconfig /all
Get-NetAdapter
Get-ADDomain
Get-ADDomainController
Get-Service NTDS,DNS,Netlogon,KDC
Get-Service VMTools
Get-DnsServerZone
Get-DnsClientServerAddress
dcdiag /test:dns
```

### Active Directory Object Verification

```powershell
Get-ADOrganizationalUnit -Filter *

Get-ADGroup -Filter *

Get-ADUser -Filter * -Properties Department,Enabled

Get-ADComputer -Identity "PC01" |
Select-Object Name, DistinguishedName
```

### Employee Group Membership Verification

```powershell
Get-ADPrincipalGroupMembership -Identity "james.miller"

Get-ADPrincipalGroupMembership -Identity "sarah.wilson"

Get-ADPrincipalGroupMembership -Identity "michael.brown"
```

### Workstation Verification

```powershell
hostname
ipconfig /all
Get-NetAdapter
Get-DnsClientServerAddress
ping 192.168.50.10

Test-NetConnection 192.168.50.10 -Port 389

Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain

Test-ComputerSecureChannel -Verbose

nltest /dsgetdc:corp.example.test
```

### Employee Identity Verification

```powershell
hostname
whoami
$env:USERDOMAIN
$env:LOGONSERVER
```

### Employee Security Group Verification

```powershell
whoami /groups
```

### Employee Administrative Privilege Verification

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltInRole]::Administrator)
```

Expected result for a standard employee session:

```text
False
```

### Administrative Access Restriction Verification

```powershell
net session
```

Expected result for the tested standard
employee accounts:

```text
System error 5 has occurred.

Access is denied.
```

## Validation Results

### Server and Domain Services

| Test | Result |
|---|---|
| Windows Server installation | Passed |
| Static IPv4 configuration | Passed |
| Active Directory deployment | Passed |
| Domain controller promotion | Passed |
| Global Catalog verification | Passed |
| Essential domain services | Passed |
| DNS forward lookup | Passed with known limitation |
| DNS reverse lookup | Passed |
| LDAP SRV record verification | Passed |
| Domain controller connectivity | Passed |
| Domain controller DNS health | Passed |
| Domain DNS health | Passed |

### Identity and Access Management

| Test | Result |
|---|---|
| Organisational unit creation | Passed |
| Departmental security group creation | Passed |
| Employee account provisioning | Passed |
| Employee account status verification | Passed |
| Employee department attributes | Passed |
| Departmental group membership | Passed |
| Mandatory password change configuration | Passed |
| Unexpected privileged group membership check | Passed |
| First-login password change validation | Completed |

### Workstation and Endpoint Validation

| Test | Result |
|---|---|
| Windows 11 installation | Passed |
| VMware Tools installation | Passed |
| Workstation hostname configuration | Passed |
| Static IPv4 configuration | Passed |
| Workstation DNS configuration | Passed |
| Domain controller connectivity | Passed |
| DNS forward resolution | Passed |
| LDAP SRV record resolution | Passed |
| LDAP port 389 connectivity | Passed |
| Active Directory domain join | Passed |
| Domain membership verification | Passed |
| Secure channel verification | Passed |
| Domain controller discovery | Passed |
| Computer OU placement | Passed |

### Employee Authentication and Security

| Test | Result |
|---|---|
| IT employee domain authentication | Passed |
| HR employee domain authentication | Passed |
| Finance employee domain authentication | Passed |
| IT employee security group verification | Passed |
| HR employee security group verification | Passed |
| Finance employee security group verification | Passed |
| First-login password changes | Completed |
| IT standard user privilege verification | Passed |
| HR standard user privilege verification | Passed |
| Finance standard user privilege verification | Passed |
| Restricted administrative access | Passed for all employees |
| IT employee UAC credential protection | Passed |
| Employee onboarding service request | Closed |

### Planned Infrastructure Validation

| Test | Status |
|---|---|
| Departmental SMB file sharing | Planned |
| SMB share permissions | Planned |
| NTFS permissions | Planned |
| Authorised departmental access | Planned |
| Unauthorised departmental access restrictions | Planned |
| Network drive mapping | Planned |
| Group Policy application | Planned |
| Endpoint security verification | Planned |
| Windows Firewall verification | Planned |
| Security event monitoring | Planned |

## Virtual Machine Snapshots

| Virtual Machine | Snapshot Name | Purpose |
|---|---|---|
| DC01 | Pre-Active-Directory | Recovery before Active Directory deployment |
| DC01 | DC01-AD-DNS-Baseline | Validated AD DS and DNS configuration |
| DC01 | DC01-AD-User-Provisioning-Complete | Completed employee account provisioning |
| PC01 | PC01-Domain-Joined-Baseline | Validated workstation domain integration |
| PC01 | PC01-Employee-Authentication-Complete | Completed employee authentication and least-privilege validation |

Snapshots provide recovery points before
implementing additional infrastructure,
access management and security configurations.

### Employee Authentication Recovery Baseline

The PC01 employee authentication baseline
preserves the workstation state following:

- Successful domain integration.
- Domain secure channel verification.
- Computer organisational unit placement.
- IT employee authentication.
- HR employee authentication.
- Finance employee authentication.
- First-login password change validation.
- Departmental security group verification.
- Standard user privilege verification.
- Administrative access restriction testing.

This snapshot provides a workstation recovery
point before implementing departmental shared
folders, network drive mapping and Group Policy.

Snapshots are used for lab recovery and do not
replace independent system backups.

Restoring an older domain-joined workstation
snapshot may require secure channel verification
or repair if its computer account password no
longer matches Active Directory.

## Incident Management

| Ticket | Incident | Status |
|---|---|---|
| INC-000 | Virtual machine boot failure | Resolved |
| INC-002 | DNS resolution timeouts | Mitigated |
| INC-006 | Workstation domain join issue | Resolved |

These incidents represent actual technical
issues encountered during the deployment
and configuration of the lab.

Detailed troubleshooting procedures, findings
and supporting evidence are available in the
support ticket documentation.

## Service Request Management

| Ticket | Service Request | Status |
|---|---|---|
| REQ-001 | Employee onboarding | Closed |

All three employee accounts have been provisioned.

Workstation authentication, first-login password
changes, departmental security group verification
and least-privilege validation have been completed.

No outstanding actions remain within the
employee onboarding request scope.

Departmental shared folder access will be
configured and validated separately.

Detailed service request documentation:

[REQ-001 - Employee Onboarding](../04-support-tickets/REQ-001-employee-onboarding.md)

## Workstation Deployment Evidence

### Successful Domain Join

![Domain join success](../07-screenshots/67-pc01-domain-join-success.png)

### Domain Membership Verification

![Domain membership verification](../07-screenshots/68-pc01-domain-membership-verification.png)

### Computer Organisational Unit

![Computer OU verification](../07-screenshots/71-pc01-computer-ou-aduc.png)

### IT Employee Security Group Verification

![IT employee security group verification](../07-screenshots/74-employee-security-group-verification.png)

### Workstation Baseline Snapshot

![Workstation baseline snapshot](../07-screenshots/78-pc01-domain-joined-baseline-snapshot.png)

## Employee Authentication Evidence

### HR Employee Domain Authentication

![HR employee domain authentication](../07-screenshots/80-hr-employee-domain-login-verification.webp)

### HR Employee Security Group Verification

![HR employee security group verification](../07-screenshots/81-hr-employee-security-group-verification.webp)

### HR Employee Least-Privilege Verification

![HR employee least-privilege verification](../07-screenshots/82-hr-employee-least-privilege-verification.webp)

### Finance Employee Domain Authentication

![Finance employee domain authentication](../07-screenshots/84-finance-employee-domain-login-verification.webp)

### Finance Employee Security Group Verification

![Finance employee security group verification](../07-screenshots/85-finance-employee-security-group-verification.webp)

### Finance Employee Least-Privilege Verification

![Finance employee least-privilege verification](../07-screenshots/86-finance-employee-least-privilege-verification.webp)

### Employee Authentication Recovery Snapshot

![Employee authentication recovery snapshot](../07-screenshots/87-pc01-employee-authentication-complete-snapshot.png)

Additional employee provisioning, first-login
password change and access validation evidence
is available in the Active Directory documentation
and REQ-001 service request.

## Known Limitations

### DNS Resolution Behaviour

Default nslookup queries without a trailing dot may
experience DNS resolution delays.

Queries using the -nosearch option or an absolute
fully qualified domain name completed without
observed timeouts.

DNS suffix searching is a suspected contributing
factor, but the exact cause of all timeouts has
not been confirmed through packet-level analysis.

Domain controller connectivity and DNS health
checks passed successfully.

See INC-002 for detailed troubleshooting.

### Network Isolation

The virtual machines operate within an isolated
host-only network without configured internet access.

External connectivity and internet-dependent
services are outside the current lab scope.

### Infrastructure Redundancy

The environment uses a single domain controller
and does not currently provide high availability
or domain controller redundancy.

### File Services Architecture

Departmental file services are planned to be
implemented on DC01 to limit virtual machine
resource consumption.

In a production enterprise environment, file
services would generally be separated from
domain controller infrastructure.

### Access Management Scope

Employee authentication and standard user
privilege validation have been completed.

Departmental security group membership does not
automatically enforce file and folder permissions.

SMB and NTFS permissions must be configured
and tested separately.

### Recovery Limitations

Virtual machine snapshots are available for
controlled lab recovery.

Independent backups and disaster recovery
infrastructure have not been implemented.

### Operating System Licensing

The lab uses Windows Server and Windows 11
Evaluation editions for educational purposes.

Evaluation licensing periods may limit
long-term uninterrupted operation.

## Security Considerations

- Use fictional employee accounts.
- Isolate the lab from production networks.
- Apply least-privilege access principles.
- Use secure dynamic DNS updates.
- Never publish passwords or sensitive information.
- Retain IPv6 protocol support.
- Use standard domain accounts for employees.
- Assign access through security groups.
- Require password changes at first login.
- Verify employee security token memberships.
- Verify administrative access restrictions.
- Maintain UAC credential protection.
- Separate administrative and employee accounts.
- Protect organisational units from accidental deletion.
- Create snapshots before major configuration changes.
- Validate system health after configuration changes.
- Document incidents and remediation procedures.
- Distinguish completed security tests from planned controls.

## Current Progress

### Phase 1 - Lab Infrastructure

- [x] Hypervisor selection
- [x] Host hardware assessment
- [x] Virtual machine resource planning
- [x] ISO downloads completed
- [x] Windows Server 2022 installation
- [x] Virtual network configuration
- [x] Static IPv4 configuration
- [x] VMware Tools installation

### Phase 2 - Active Directory and DNS

- [x] Active Directory installation
- [x] Domain controller promotion
- [x] DNS server configuration
- [x] Forward lookup verification
- [x] Reverse lookup zone configuration
- [x] PTR record configuration
- [x] LDAP SRV record verification
- [x] DNS troubleshooting and mitigation
- [x] Domain controller DNS health verification
- [x] Active Directory and DNS baseline snapshot

### Phase 3 - Identity and Access Management

- [x] Organisational unit creation
- [x] Security group creation
- [x] Employee account provisioning
- [x] Employee department attribute configuration
- [x] Departmental group membership assignment
- [x] Mandatory password change configuration
- [x] Employee account security validation
- [x] Employee provisioning baseline snapshot

### Phase 4 - Workstation Deployment

- [x] Windows 11 workstation installation
- [x] Workstation VMware Tools installation
- [x] Workstation hostname configuration
- [x] Workstation static IP configuration
- [x] Workstation DNS configuration
- [x] Domain controller connectivity verification
- [x] Workstation domain joining
- [x] Domain join troubleshooting
- [x] Domain membership verification
- [x] Secure channel verification
- [x] Domain controller discovery
- [x] Computer OU placement
- [x] Workstation baseline snapshot
- [x] IT employee authentication
- [x] HR employee authentication
- [x] Finance employee authentication
- [x] First-login password change validation
- [x] IT employee security group verification
- [x] HR employee security group verification
- [x] Finance employee security group verification
- [x] IT least-privilege access verification
- [x] HR least-privilege access verification
- [x] Finance least-privilege access verification
- [x] Administrative access restriction verification
- [x] IT employee UAC credential protection verification
- [x] Employee onboarding validation
- [x] REQ-001 service request closure
- [x] Employee authentication baseline snapshot

### Phase 5 - File Services and Access Management

- [ ] Departmental shared folder creation
- [ ] SMB file sharing configuration
- [ ] SMB share permission configuration
- [ ] NTFS permission configuration
- [ ] Departmental security group permission assignment
- [ ] Role-based access control
- [ ] Authorised access verification
- [ ] Unauthorised access verification
- [ ] Employee file creation and modification testing
- [ ] Network drive mapping
- [ ] Shared folder access troubleshooting
- [ ] INC-005 shared folder access incident
- [ ] File services documentation
- [ ] File services baseline snapshot

### Phase 6 - Group Policy and IT Support

- [ ] Group Policy configuration
- [ ] User-based Group Policy configuration
- [ ] Computer-based Group Policy configuration
- [ ] Group Policy verification
- [ ] Password reset incident
- [ ] Account unlocking incident
- [ ] Employee offboarding
- [ ] PowerShell administration and automation
- [ ] Knowledge base documentation

### Phase 7 - Endpoint Security and Monitoring

- [ ] Endpoint security verification
- [ ] Microsoft Defender verification
- [ ] Windows Firewall verification
- [ ] Security event log analysis
- [ ] Failed authentication investigation
- [ ] Security auditing
- [ ] Security incident documentation
- [ ] Final infrastructure validation

## Infrastructure Milestone Summary

| Phase | Description | Status |
|---|---|---|
| Phase 1 | Lab Infrastructure | Completed |
| Phase 2 | Active Directory and DNS | Completed |
| Phase 3 | Identity and Access Management | Completed |
| Phase 4 | Workstation Deployment | Completed |
| Phase 5 | File Services and Access Management | Next |
| Phase 6 | Group Policy and IT Support | Planned |
| Phase 7 | Endpoint Security and Monitoring | Planned |

## Next Step

Infrastructure deployment, Active Directory
configuration, employee provisioning and
workstation authentication validation have
been completed.

The next practical milestone is Phase 5 -
File Services and Access Management.

Departmental shared folders will be created
on DC01.

SMB share permissions and NTFS permissions
will be configured using Active Directory
departmental security groups.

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

The table represents the intended employee
access model and has not yet been implemented.

Administrative and system access will be
retained as required for authorised management.

### Planned Implementation Activities

1. Verify server file services availability.
2. Create departmental folder structure.
3. Configure SMB file shares.
4. Configure share permissions.
5. Configure NTFS permissions.
6. Assign permissions using departmental security groups.
7. Verify authorised departmental access.
8. Verify unauthorised departmental access restrictions.
9. Test employee file creation and modification.
10. Configure network drive mapping.
11. Simulate a shared folder access incident.
12. Document configuration and validation results.
13. Create a file services recovery snapshot.

Authorised and unauthorised resource access
will be tested from PC01 using each employee's
standard domain account.

The objective is to demonstrate role-based
resource access management and least-privilege
enforcement at the file system level.

## Related Documentation

| Resource | Description |
|---|---|
| [Main Project README](../README.md) | Project overview and roadmap |
| [Active Directory Administration](../02-active-directory/README.md) | Identity management and domain integration |
| [REQ-001 - Employee Onboarding](../04-support-tickets/REQ-001-employee-onboarding.md) | Completed employee onboarding service request |
| [INC-006 - Workstation Domain Join Issue](../04-support-tickets/INC-006-workstation-domain-join-issue.md) | Domain join troubleshooting |
| [Host Hardware Assessment](../05-powershell/host-hardware-assessment.md) | Physical host resource assessment |
| [Technical Screenshots](../07-screenshots/) | Supporting technical evidence |

## Disclaimer

This environment is a personal hands-on learning
project that simulates enterprise IT infrastructure.

It does not contain production systems or real
employee information.

All employee identities and business processes
are fictional.

Infrastructure incidents documented during
deployment represent actual technical issues
encountered within the virtual lab.

This project demonstrates practical home lab
experience rather than production enterprise
administration experience.

All configuration, administration and security
validation activities are conducted for educational
and professional development purposes.
