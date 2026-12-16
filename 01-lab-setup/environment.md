# Lab Environment

## Objective

Prepare an isolated virtual environment for practising
enterprise IT support and system administration.

## Host Machine

- Operating System: Windows
- Processor: To be confirmed
- RAM: To be confirmed
- Available Storage: To be confirmed
- Hypervisor: VMware Workstation Pro

## Planned Virtual Machines

| Configuration | Server | Workstation |
|---|---|---|
| Hostname | DC01 | PC01 |
| OS | Windows Server 2022 | Windows 11 Enterprise |
| CPU | 2 cores | 2 cores |
| RAM | 4 GB | 4 GB |
| Virtual Disk | 60 GB | 64 GB |
| IP Address | 192.168.50.10 | 192.168.50.20 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| DNS Server | 192.168.50.10 | 192.168.50.10 |

## Planned Domain

corp.example.test

## Network Design

Both virtual machines will communicate through an
isolated private virtual network.

The Windows Server will provide Active Directory
Domain Services and DNS services.

The Windows 11 workstation will represent a standard
employee computer.

## Security Considerations

- Use fictional employee accounts.
- Keep the lab isolated from production networks.
- Follow least-privilege access principles.
- Never publish passwords or sensitive information.
- Create VM snapshots before major configuration changes.

## Current Progress

- VMware Workstation Pro is installed.
- Windows Server 2022 ISO download initiated.
- Windows 11 Enterprise ISO download initiated.
- GitHub documentation initiated.

## Next Step

Install Windows Server 2022 and configure the
initial virtual machine environment.
