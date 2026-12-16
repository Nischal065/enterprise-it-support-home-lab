# Host Hardware Assessment Using PowerShell

## Objective

Collect system hardware information to determine
whether the host computer can support the planned
enterprise virtual lab.

## Tools Used

- Windows PowerShell 5.1
- Common Information Model (CIM)
- Windows system information providers

## 1. Memory Assessment

Command:

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object @{Name="RAM_GB";Expression={
[math]::Round($_.TotalPhysicalMemory/1GB,2)}}
```

Result: 31.71 GB

Purpose: Determine available physical memory for
virtual machine resource allocation.

## 2. Processor Assessment

Command:

```powershell
Get-CimInstance Win32_Processor |
Select-Object Name,NumberOfCores,NumberOfLogicalProcessors
```

Results:

- Processor: Intel Core i7-13620H
- Physical cores: 10
- Logical processors: 16

Purpose: Determine CPU capacity for running
multiple virtual machines.

## 3. Storage Assessment

Command:

```powershell
Get-PSDrive -PSProvider FileSystem
```

Results:

- Used storage: 405.15 GB
- Available storage: 547.37 GB

Purpose: Confirm sufficient storage for virtual
disks, operating system installation and snapshots.

## Conclusion

The host machine has sufficient hardware resources
to run the planned Windows Server and Windows 11
virtual machines.

Each VM will initially receive 8 GB RAM,
4 virtual CPUs and an 80 GB virtual disk.

## Skills Demonstrated

- PowerShell system diagnostics
- Hardware inventory collection
- Resource capacity assessment
- Virtualisation resource planning
- Technical documentation

## Evidence

![PowerShell hardware assessment](../07-screenshots/01-host-hardware-assessment.png)
