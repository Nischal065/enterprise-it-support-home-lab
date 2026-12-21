# INC-006 — Workstation Domain Join Issue

## Incident Details

| Field | Details |
|---|---|
| Incident ID | INC-006 |
| Category | Active Directory / Authentication |
| Priority | Medium |
| Status | Resolved |
| Affected workstation | PC01 |
| Domain controller | DC01 |
| Domain | corp.example.test |
| Environment | Enterprise IT Support Home Lab |

## Issue Description

During the deployment of the Windows 11 Enterprise workstation, PC01 failed to join the Active Directory domain.

The domain join operation returned the following error:

`The user name or password is incorrect.`

The issue prevented the workstation from completing domain integration.

## Initial Assessment

The following prerequisites had already been verified:

- Static IPv4 configuration.
- Connectivity between PC01 and DC01.
- DNS forward resolution.
- LDAP SRV record resolution.
- TCP connectivity to LDAP port 389.

These results indicated that basic network connectivity and domain discovery were operational.

## Troubleshooting

1. Reviewed the domain join error message.
2. Identified authentication as the primary area for investigation.
3. Retried the operation using explicitly specified domain administrator credentials.
4. Confirmed that the domain join command was executed on PC01.
5. Successfully completed the domain join operation.
6. Restarted the workstation.
7. Verified domain membership and the secure channel.

## Root Cause Assessment

The initial failure was associated with an authentication error.

The exact reason for the original credential rejection was not conclusively established.

The issue was resolved by retrying the domain join using explicitly specified domain administrator credentials.

## Resolution

The domain join operation was completed using the following PowerShell commands:

    $cred = Get-Credential -UserName "CORP\Administrator" -Message "Enter domain administrator credentials"

    Add-Computer -DomainName "corp.example.test" -Credential $cred -Verbose

The workstation was restarted to apply the configuration.

## Post-Resolution Verification

The following commands were executed on PC01:

    Get-CimInstance Win32_ComputerSystem |
    Select-Object Name, Domain, PartOfDomain

    Test-ComputerSecureChannel -Verbose

    nltest /dsgetdc:corp.example.test

## Validation Results

| Test | Result |
|---|---|
| Domain membership | Passed |
| PartOfDomain | True |
| Secure channel | Healthy |
| Domain controller discovery | Passed |
| Domain controller IP | 192.168.50.10 |
| Employee domain authentication | Passed |

## Additional Configuration

Following successful domain integration, PC01 was moved into the custom Computers organisational unit.

Target distinguished name:

`CN=PC01,OU=Computers,OU=CORP,DC=corp,DC=example,DC=test`

Employee authentication and least-privilege access were subsequently verified.

## Supporting Evidence

| Screenshot | Description |
|---|---|
| 66 | Initial domain join authentication failure |
| 67 | Successful domain join operation |
| 68 | Domain membership and secure channel verification |
| 69 | Initial computer container |
| 70 | Computer OU verification |
| 71 | Active Directory Users and Computers verification |

## Security Considerations

- Administrative credentials were entered through a secure credential prompt.
- Passwords were not included in scripts or documentation.
- Windows Firewall was not disabled during troubleshooting.
- Existing network isolation was maintained.
- Employee accounts retained standard user privileges.

## Lessons Learned

- Verify network and DNS connectivity before investigating authentication failures.
- Distinguish between local and domain administrator credentials.
- Confirm the target computer before executing administrative commands.
- Verify the secure channel after joining a domain.
- Document confirmed findings without making unsupported root cause assumptions.

## Final Status

Resolved.

PC01 successfully joined the Active Directory domain and established a healthy secure channel with DC01.

## Skills Demonstrated

- Active Directory administration
- Windows workstation deployment
- Authentication troubleshooting
- PowerShell administration
- DNS and LDAP validation
- Incident management
- Post-resolution verification
- Technical documentation

## Disclaimer

This incident occurred during the configuration of an isolated personal enterprise IT support home lab.
