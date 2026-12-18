# Lab Environment

## Objective

Prepare an isolated virtual environment for practising
enterprise IT support and system administration.

## Host Machine

| Component | Specification |
|---|---|
| Operating System | Windows |
| Processor | Intel Core i7-13620H (13th Gen) |
| Physical CPU Cores | 10 |
| Logical Processors | 16 |
| Available Physical RAM | 31.71 GB |
| Available Disk Storage | 547.37 GB |
| Hypervisor | VMware Workstation Pro |

## Hardware Assessment

Host hardware specifications were collected using
Windows PowerShell before allocating virtual machine
resources.

The assessment confirmed that the host has sufficient
CPU, memory and storage resources to support two
virtual machines simultaneously.

## Planned Virtual Machines

| Configuration | Server | Workstation |
|---|---|---|
| Hostname | DC01 | PC01 |
| OS | Windows Server 2022 | Windows 11 Enterprise |
| Virtual CPUs | 4 | 4 |
| RAM | 8 GB | 8 GB |
| Virtual Disk | 80 GB | 80 GB |
| IP Address | 192.168.50.10 | 192.168.50.20 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| DNS Server | 192.168.50.10 | 192.168.50.10 |

## Planned Domain

corp.example.test

## Network Design

Both virtual machines will communicate through an
isolated private VMware virtual network.

The server will provide Active Directory Domain
Services and DNS services.

The workstation will represent a standard employee
computer.

## Security Considerations

- Use fictional employee accounts.
- Isolate the lab from production networks.
- Apply least-privilege access principles.
- Never publish passwords or sensitive information.
- Create snapshots before major configuration changes.

## Current Progress

- [x] Hypervisor selection
- [x] Host hardware assessment
- [x] Virtual machine resource planning
- [ ] ISO downloads completed
- [ ] Virtual machine installation
- [ ] Virtual network configuration

## Next Step

Install Windows Server 2022 and configure the
initial virtual machine environment.

## Active Directory and DNS Configuration

| Component | Configuration |
|---|---|
| Hypervisor | VMware Workstation Pro |
| Operating System | Windows Server 2022 Standard Evaluation |
| Server Name | DC01 |
| Domain | corp.example.test |
| NetBIOS Name | CORP |
| Domain Functional Level | Windows Server 2016 |
| Virtual Network | VMnet2 - Host-only |
| Subnet | 192.168.50.0/24 |
| Static IP | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | None |
| DNS Server | 192.168.50.10 |
| VMware DHCP | Disabled |
| IPv6 Protocol | Enabled |
| Reverse Lookup Zone | 50.168.192.in-addr.arpa |
| Dynamic DNS Updates | Secure |
| VMware Tools | Installed and running |

## Installed Server Roles

- Active Directory Domain Services
- DNS Server
- File and Storage Services

## Validation

- Active Directory domain verified
- Global Catalog verified
- Essential domain services running
- Forward and reverse DNS records verified
- LDAP SRV records verified
- Domain controller DNS health checks passed

## Known Issues

Default nslookup queries may experience suffix-related
delays. Absolute DNS queries and queries using -nosearch
completed without observed timeouts.

See INC-002 for troubleshooting details.

