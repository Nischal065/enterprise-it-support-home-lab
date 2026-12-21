
# INC-006 - Workstation Domain Join Issue

## Ticket Information

| Field | Details |
|---|---|
| Ticket ID | INC-006 |
| Request Type | Incident |
| Category | Active Directory and Authentication |
| Priority | P3 - Normal |
| Status | Resolved |
| Assigned To | IT Support |
| Affected Device | PC01 |
| Environment | Enterprise Home Lab |

## Issue Description

During the deployment of the Windows 11 Enterprise
workstation, PC01 failed to join the Active Directory
domain corp.example.test.

The domain join operation returned the following
error message:

> The user name or password is incorrect.

The authentication failure prevented the workstation
from completing domain integration.

## Affected Environment

| Component | Configuration |
|---|---|
| Workstation | PC01 |
| Operating System | Windows 11 Enterprise Evaluation |
| Workstation IP | 192.168.50.20 |
| Domain Controller | DC01 |
| Domain Controller IP | 192.168.50.10 |
| Domain | corp.example.test |
| DNS Server | 192.168.50.10 |
| Network | VMnet2 - Host-only |

## Initial Assessment

The following network and domain connectivity
checks had been completed successfully:

- Static IPv4 configuration.
- Connectivity between PC01 and DC01.
- DNS forward lookup.
- LDAP SRV record resolution.
- TCP connectivity to LDAP port 389.

The results indicated that basic network connectivity
and domain discovery were operational.

The investigation therefore focused on authentication
and domain administrator credentials.

## Actions Taken

1. Reviewed the domain join error message.
2. Confirmed that network connectivity was operational.
3. Identified authentication as the primary area
   for investigation.
4. Confirmed the target workstation hostname.
5. Explicitly specified domain administrator credentials.
6. Retried the domain join operation on PC01.
7. Successfully joined the Active Directory domain.
8. Restarted the workstation.
9. Verified domain membership.
10. Verified the secure channel with the domain controller.
11. Verified domain controller discovery.
12. Moved PC01 into the custom Computers OU.
13. Verified employee domain authentication.

## Root Cause Assessment

The initial domain join failure was associated
with an authentication error.

The exact reason for the original credential
rejection was not conclusively established.

The issue was resolved by retrying the domain
join operation using explicitly specified
domain administrator credentials.

## Resolution

The following PowerShell commands were executed
on PC01.

### Specify Domain Administrator Credentials

```powershell
$cred = Get-Credential -UserName "CORP\Administrator" -Message "Enter domain administrator credentials"
```

### Join Active Directory Domain

```powershell
Add-Computer -DomainName "corp.example.test" -Credential $cred -Verbose
```

### Restart Workstation

```powershell
Restart-Computer
```

## Post-Resolution Verification

### Verify Domain Membership

```powershell
Get-CimInstance Win32_ComputerSystem |
Select-Object Name, Domain, PartOfDomain
```

### Verify Secure Channel

```powershell
Test-ComputerSecureChannel -Verbose
```

### Verify Domain Controller Discovery

```powershell
nltest /dsgetdc:corp.example.test
```

### Move Workstation to Computers OU

The following command was executed on DC01.

```powershell
Get-ADComputer -Identity "PC01" |
Move-ADObject -TargetPath "OU=Computers,OU=CORP,DC=corp,DC=example,DC=test"
```

## Security Considerations

- Used a secure credential prompt.
- Protected domain administrator credentials.
- Avoided storing passwords in PowerShell scripts.
- Maintained private network isolation.
- Avoided unnecessary firewall configuration changes.
- Maintained standard employee account privileges.
- Verified the workstation trust relationship.
- Applied organisational unit-based computer management.

## Validation

| Validation Check | Result |
|---|---|
| Workstation network connectivity | Passed |
| DNS resolution | Passed |
| LDAP SRV record resolution | Passed |
| LDAP port connectivity | Passed |
| Domain join operation | Passed |
| Workstation restart | Completed |
| Domain membership | Passed |
| Secure channel verification | Passed |
| Domain controller discovery | Passed |
| Computer OU placement | Passed |
| Employee domain authentication | Passed |

## Evidence

### Initial Domain Join Failure

![Domain join failure](../07-screenshots/66-pc01-domain-join-failure.png)

### Successful Domain Join

![Domain join success](../07-screenshots/67-pc01-domain-join-success.png)

### Domain Membership Verification

![Domain membership verification](../07-screenshots/68-pc01-domain-membership-verification.png)

### Default Computer Container

![Default computer container](../07-screenshots/69-pc01-default-computer-container.png)

### Computer OU Verification

![Computer OU verification](../07-screenshots/70-pc01-computer-ou-verification.png)

### Active Directory GUI Verification

![Active Directory computer verification](../07-screenshots/71-pc01-computer-ou-aduc.png)

## Resolution Summary

The workstation successfully joined the
corp.example.test Active Directory domain
after retrying the operation using explicitly
specified domain administrator credentials.

Post-restart validation confirmed that PC01
was a domain member and maintained a healthy
secure channel with DC01.

The workstation was subsequently moved into
the custom CORP Computers organisational unit.

Employee domain authentication was also
successfully verified.

## Lessons Learned

- Verify network connectivity before investigating
  authentication issues.
- Distinguish between local and domain credentials.
- Confirm the target computer before executing
  administrative commands.
- Verify domain membership after restarting.
- Validate the secure channel following domain joining.
- Document confirmed findings without making
  unsupported root cause assumptions.

## Pending Actions

None.

The domain join incident has been resolved
and workstation functionality has been verified.

## Skills Demonstrated

- Incident management
- Level 1 IT support
- Windows workstation administration
- Active Directory administration
- Domain join troubleshooting
- Authentication troubleshooting
- DNS and LDAP validation
- PowerShell administration
- Organisational unit management
- Security-conscious troubleshooting
- Post-resolution verification
- Technical documentation

## Disclaimer

This incident represents an actual technical issue
encountered during the configuration of an isolated
personal enterprise IT support home lab.

It does not represent a production enterprise incident.
