# Lab Environment

## Objective

Design and deploy an isolated enterprise IT support
environment to develop practical skills in Windows
Server administration, Active Directory, networking,
endpoint management and technical troubleshooting.

## Host Machine

| Component | Specification |
|---|---|
| Operating System | Windows |
| Processor | Intel Core i7-13620H (13th Gen) |
| Physical CPU Cores | 10 |
| Logical Processors | 16 |
| Physical RAM | 31.71 GB |
# Lab Environment

## Objective

Design and deploy an isolated enterprise IT support
environment to develop practical skills in Windows
Server administration, Active Directory, networking,
endpoint management and technical troubleshooting.

## Host Machine

| Component | Specification |
|---|---|
| Operating System | Windows |
| Processor | Intel Core i7-13620H (13th Gen) |
| Physical CPU Cores | 10 |
| Logical Processors | 16 |
| Physical RAM | 31.71 GB |
| Available Disk Storage | 547.37 GB |
| Hypervisor | VMware Workstation Pro |

## Hardware Assessment

Host hardware specifications were collected using
Windows PowerShell before allocating virtual machine
resources.

The assessment confirmed that the host has sufficient
CPU, memory and storage resources to support two
virtual machines simultaneously.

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
| Network Adapter | VMnet2 | VMnet2 |
| VMware Tools | Installed | Installed |
| Deployment Status | Operational | Operational |

Both virtual machines have been successfully deployed
and configured within the isolated lab network.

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
| Administrative Elevation | Administrator Credentials Required |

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

## Network Architecture

```mermaid
flowchart TD
    A["Host Laptop - VMware Workstation Pro"]
    B["VMnet2 - Host-only Network<br/>192.168.50.0/24"]
    C["DC01 - Windows Server 2022<br/>192.168.50.10"]
    D["PC01 - Windows 11 Enterprise<br/>192.168.50.20"]
    E["Active Directory and DNS"]
    F["Domain: corp.example.test"]
    G["Standard Domain Users"]

    A --- B
    B --- C
    B --- D
    C --- E
    E --- F
    D -. Domain Membership .-> F
    G --> D
```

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

## Departmental Security Groups

| Security Group | Group Scope | Group Type |
|---|---|---|
| SG-IT | Global | Security |
| SG-HR | Global | Security |
| SG-Finance | Global | Security |

Departmental security groups have been created
to support centralised access management and
future role-based resource permissions.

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
password change requirements have been configured.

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

## Installed Server Roles

- Active Directory Domain Services (AD DS)
- DNS Server
- File and Storage Services

## Essential Services

| Service | Purpose | Status |
|---|---|---|
| NTDS | Active Directory Domain Services | Running |
| DNS | Domain name resolution | Running |
| Netlogon | Domain authentication support | Running |
| KDC | Kerberos authentication | Running |
| VMTools | Virtual machine integration | Running |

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

## Employee Authentication and Access Validation

James Miller successfully authenticated on PC01
using his Active Directory domain account.

The employee's departmental security group
membership was verified.

Administrative privilege checks confirmed that
the employee did not possess local administrator
privileges.

An attempted administrative command returned
System Error 5 - Access is denied.

Windows User Account Control required administrator
credentials when requesting administrative elevation.

These results demonstrate successful domain
authentication and least-privilege enforcement
for the tested employee account.

Authentication testing for the HR and Finance
employee accounts remains pending.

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

### Employee Access Verification

```powershell
whoami

whoami /groups

([Security.Principal.WindowsPrincipal] `
[Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole(
[Security.Principal.WindowsBuiltInRole]::Administrator)

net session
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
| Departmental group membership | Passed |
| Mandatory password change configuration | Passed |
| Unexpected privileged group membership check | Passed |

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
| IT employee domain authentication | Passed |
| IT employee security group verification | Passed |
| Standard user privilege verification | Passed |
| Restricted administrative access | Passed |
| UAC credential protection | Passed |
| HR employee authentication | Pending |
| Finance employee authentication | Pending |

## Virtual Machine Snapshots

| Virtual Machine | Snapshot Name | Purpose |
|---|---|---|
| DC01 | Pre-Active-Directory | Recovery before Active Directory deployment |
| DC01 | DC01-AD-DNS-Baseline | Validated AD DS and DNS configuration |
| DC01 | DC01-AD-User-Provisioning-Complete | Completed employee account provisioning |
| PC01 | PC01-Domain-Joined-Baseline | Validated workstation domain integration |

Snapshots provide recovery points before
implementing additional infrastructure,
access management and security configurations.

Snapshots are used for lab recovery and do not
replace independent system backups.

## Incident Management

| Ticket | Incident | Status |
|---|---|---|
| INC-000 | Virtual machine boot failure | Resolved |
| INC-002 | DNS resolution timeouts | Mitigated |
| INC-006 | Workstation domain join issue | Resolved |

Detailed troubleshooting procedures, findings and
supporting evidence are available in the support
tickets directory.

## Service Request Management

| Ticket | Service Request | Status |
|---|---|---|
| REQ-001 | Employee onboarding | Provisioned - IT User Login Validated |

All three employee accounts have been provisioned.

Workstation authentication and least-privilege
validation have been completed for the IT employee.

Additional employee authentication testing
remains pending.

## Workstation Deployment Evidence

### Successful Domain Join

![Domain join success](../07-screenshots/67-pc01-domain-join-success.png)

### Domain Membership Verification

![Domain membership verification](../07-screenshots/68-pc01-domain-membership-verification.png)

### Computer Organisational Unit

![Computer OU verification](../07-screenshots/71-pc01-computer-ou-aduc.png)

### Employee Security Group Verification

![Employee security group verification](../07-screenshots/74-employee-security-group-verification.png)

### Workstation Baseline Snapshot

![Workstation baseline snapshot](../07-screenshots/78-pc01-domain-joined-baseline-snapshot.png)

## Known Limitations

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

The virtual machines operate within an isolated
host-only network without configured internet access.

The environment uses a single domain controller
and does not currently provide high availability
or domain controller redundancy.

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
- Verify administrative access restrictions.
- Maintain UAC credential protection.
- Create snapshots before major configuration changes.
- Validate system health after configuration changes.
- Document incidents and remediation procedures.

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
- [x] Reverse lookup zone configuration
- [x] DNS troubleshooting and mitigation
- [x] Domain controller DNS health verification
- [x] Active Directory and DNS baseline snapshot

### Phase 3 - Identity and Access Management

- [x] Organisational unit creation
- [x] Security group creation
- [x] Employee account provisioning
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
- [x] Secure channel verification
- [x] Computer OU placement
- [x] IT employee authentication
- [x] Employee security group verification
- [x] Least-privilege access verification
- [x] Administrative access restriction verification
- [x] UAC credential protection verification
- [x] Workstation baseline snapshot
- [ ] HR employee authentication
- [ ] Finance employee authentication

### Phase 5 - File Services and Access Management

- [ ] Departmental shared folder creation
- [ ] SMB share configuration
- [ ] NTFS permission configuration
- [ ] Role-based access control
- [ ] Authorised access verification
- [ ] Unauthorised access verification
- [ ] Network drive mapping
- [ ] Shared folder access troubleshooting

### Phase 6 - Group Policy and IT Support

- [ ] Group Policy configuration
- [ ] Group Policy verification
- [ ] Password reset incident
- [ ] Account unlocking incident
- [ ] Employee offboarding
- [ ] PowerShell administration and automation

### Phase 7 - Endpoint Security and Monitoring

- [ ] Endpoint security verification
- [ ] Windows Firewall verification
- [ ] Security event log analysis
- [ ] Failed authentication investigation
- [ ] Security auditing
- [ ] Final infrastructure validation

## Next Step

Complete authentication testing for the remaining
employee accounts and configure departmental shared
folders on DC01.

Implement SMB share permissions and NTFS permissions
using Active Directory security groups.

Validate authorised and unauthorised access from
the Windows 11 domain workstation to demonstrate
role-based access control and least-privilege
enforcement.

## Disclaimer

This environment is a personal hands-on learning
project that simulates enterprise IT infrastructure.

It does not contain production systems or real
employee information.

| Available Disk Storage | 547.37 GB |
| Hypervisor | VMware Workstation Pro |

## Hardware Assessment

Host hardware specifications were collected using
Windows PowerShell before allocating virtual machine
resources.

The assessment confirmed that the host has sufficient
CPU, memory and storage resources to support two
virtual machines simultaneously.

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
| Deployment Status | Operational | Planned |

Workstation specifications represent the planned
configuration and will be verified after deployment.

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

## Network Architecture

```mermaid
flowchart TD
    A["Host Laptop - VMware Workstation Pro"]
    B["VMnet2 - Host-only Network"]
    C["DC01 - Windows Server 2022"]
    D["PC01 - Windows 11 Enterprise - Planned"]
    E["Active Directory and DNS"]

    A --- B
    B --- C
    B --- D
    C --- E
```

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

## DNS Configuration

| Component | Configuration |
|---|---|
| Primary DNS Server | 192.168.50.10 |
| Forward Lookup Zone | corp.example.test |
| AD Service Records Zone | _msdcs.corp.example.test |
| Reverse Lookup Zone | 50.168.192.in-addr.arpa |
| Dynamic DNS Updates | Secure |
| A Record | dc01.corp.example.test |
| PTR Record | 192.168.50.10 |
| LDAP SRV Port | 389 |

## Installed Server Roles

- Active Directory Domain Services (AD DS)
- DNS Server
- File and Storage Services

## Essential Services

| Service | Purpose | Status |
|---|---|---|
| NTDS | Active Directory Domain Services | Running |
| DNS | Domain name resolution | Running |
| Netlogon | Domain authentication support | Running |
| KDC | Kerberos authentication | Running |
| VMTools | Virtual machine integration | Running |

## PowerShell Verification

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

## Validation Results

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

## Incident Management

| Ticket | Incident | Status |
|---|---|---|
| INC-000 | Virtual machine boot failure | Resolved |
| INC-001 | VMware clipboard integration failure | Resolved |
| INC-002 | DNS resolution timeouts | Mitigated |

Detailed troubleshooting procedures, findings and
supporting evidence are available in the support
tickets directory.

## Known Limitations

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

## Security Considerations

- Use fictional employee accounts.
- Isolate the lab from production networks.
- Apply least-privilege access principles.
- Use secure dynamic DNS updates.
- Never publish passwords or sensitive information.
- Retain IPv6 protocol support.
- Create snapshots before major configuration changes.
- Validate system health after configuration changes.
- Document incidents and remediation procedures.

## Current Progress

- [x] Hypervisor selection
- [x] Host hardware assessment
- [x] Virtual machine resource planning
- [x] ISO downloads completed
- [x] Windows Server 2022 installation
- [x] Virtual network configuration
- [x] Static IPv4 configuration
- [x] VMware Tools installation
- [x] Active Directory installation
- [x] Domain controller promotion
- [x] DNS server configuration
- [x] Reverse lookup zone configuration
- [x] DNS troubleshooting and mitigation
- [x] Domain controller DNS health verification
- [ ] Organisational unit creation
- [ ] Security group creation
- [ ] Employee account provisioning
- [ ] Windows 11 workstation installation
- [ ] Workstation domain joining
- [ ] Password reset and account unlocking
- [ ] Group Policy configuration
- [ ] Endpoint security verification

## Next Step

Configure Active Directory organisational units,
security groups and fictional employee accounts
to simulate enterprise employee onboarding and
identity management.

## Disclaimer

This environment is a personal hands-on learning
project that simulates enterprise IT infrastructure.
It does not contain production systems or real
employee information.
