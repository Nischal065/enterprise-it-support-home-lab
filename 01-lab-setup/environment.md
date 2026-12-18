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
