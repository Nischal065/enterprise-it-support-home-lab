# Enterprise Lab Network Configuration

## Objective

Configure a dedicated private virtual network and
assign a static IPv4 address to Windows Server
in preparation for Active Directory and DNS.

## Network Design

| Component | Configuration |
|---|---|
| Virtual Network | VMnet2 |
| Network Type | Host-only |
| Subnet | 192.168.50.0/24 |
| Subnet Mask | 255.255.255.0 |
| DHCP | Disabled |
| External Connectivity | Not required |

## Previous Configuration

The server initially received its network settings
automatically through VMware NAT networking.

- IP Address: 192.168.193.129
- Default Gateway: 192.168.193.2
- DHCP: Enabled

This configuration was replaced with a static
IP configuration for the enterprise lab.

## DC01 Network Configuration

| Property | Verified Value |
|---|---|
| Hostname | DC01 |
| Network Adapter | Ethernet0 |
| IPv4 Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| Prefix Length | 24 |
| Default Gateway | None |
| Preferred DNS | 192.168.50.10 |
| DHCP | Disabled |

## PowerShell Configuration

Disable DHCP:

```powershell
Set-NetIPInterface -InterfaceAlias "Ethernet0" -AddressFamily IPv4 -Dhcp Disabled
```

Assign static IPv4 address:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.50.10 -PrefixLength 24
```

Configure preferred DNS:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.50.10
```

## Verification

```powershell
hostname
Get-NetAdapter
ipconfig /all
```

The output confirmed that the hostname, static
IPv4 address, subnet mask and preferred DNS
settings matched the planned configuration.

## Troubleshooting

An initial PowerShell command failed due to
incorrect cmdlet and parameter syntax.

The error was investigated and corrected by
following the PowerShell Verb-Noun naming
convention and using the correct parameter names.

The corrected commands executed successfully.

## Security Considerations

- Use a dedicated private virtual network.
- Avoid unnecessary external network access.
- Assign predictable IP addresses to servers.
- Maintain accurate network documentation.

## Skills Demonstrated

- IPv4 addressing and subnetting
- VMware virtual networking
- Static IP configuration
- DHCP and DNS configuration
- PowerShell administration
- Command-line troubleshooting
- Network configuration verification

## Evidence

![VMnet2 configuration](../07-screenshots/10-vmnet2-network-configuration.png)

![DC01 network adapter](../07-screenshots/11-dc01-network-adapter.png)

![Static IP verification](../07-screenshots/12-dc01-static-ip-verification.png)

## Next Step

Install Active Directory Domain Services and DNS,
then promote DC01 to a domain controller.
