# INC-002 — DNS Resolution Timeouts

## Incident Details
- Affected device: DC01
- Operating system: Windows Server 2022
- Domain: corp.example.test
- IP address: 192.168.50.10
- Category: Networking / DNS
- Priority: Medium
- Status: Mitigated — known limitation documented

## Issue Description
DNS queries returned repeated timeouts and displayed
an unknown DNS server after Active Directory deployment.

Although hostname resolution eventually succeeded,
the delays required further investigation.

## Troubleshooting Steps
1. Verified Active Directory and DNS services.
2. Inspected IPv4 and IPv6 DNS client configuration.
3. Verified DNS A and LDAP SRV records.
4. Performed domain controller DNS health checks.
5. Inspected existing forward and reverse lookup zones.
6. Identified a missing reverse lookup zone.
7. Confirmed that IPv4 PTR resolution was failing.
8. Investigated IPv6 loopback DNS behaviour.
9. Compared DNS queries with and without suffix searching.

## Findings
- The reverse lookup zone for 192.168.50.0/24 was missing.
- IPv4 PTR resolution failed before remediation.
- IPv6 loopback reverse queries experienced timeouts.
- DNS suffix searching appeared to contribute to delays.
- Active Directory DNS health checks passed.

## Resolution and Mitigation
- Created an AD-integrated reverse lookup zone.
- Configured secure dynamic DNS updates.
- Created a PTR record for DC01.
- Configured 192.168.50.10 as the IPv4 DNS server.
- Verified that no IPv6 DNS server entry remained.
- Retained the IPv6 protocol.
- Verified absolute DNS queries and reverse resolution.

## Verification
- Forward A record: Successful
- Reverse PTR record: Successful
- LDAP SRV record: Successful
- Domain controller connectivity: Passed
- Domain controller DNS health: Passed
- Domain DNS health: Passed

## Known Limitation
Default nslookup queries without a trailing dot may
still experience delays.

Queries using -nosearch or a trailing dot completed
without observed timeouts.

The exact underlying cause of all timeouts was not
confirmed through packet-level analysis.

The IPv4 DNS configuration is a lab-specific workaround,
not a general production recommendation.

## User Communication
The server could resolve domain names, but some DNS
queries experienced delays. I identified missing reverse
DNS configuration, corrected it, and verified essential
domain services. Remaining query-specific delays were
documented for further investigation if required.

## Skills Demonstrated
- Structured network troubleshooting
- DNS A, PTR and SRV records
- Active Directory administration
- PowerShell diagnostics
- Secure DNS configuration
- Change verification
- Incident documentation

## Evidence

### Initial DNS Issue
![DNS Timeouts](../../07-screenshots/22-ad-services-dns-verification.png)

### Reverse Lookup Failure
![Reverse Lookup Diagnostics](../../07-screenshots/28-dns-reverse-lookup-diagnostics.png)

### Reverse Zone and PTR Configuration
![Reverse Zone and PTR](../../07-screenshots/29-dns-reverse-zone-and-ptr.png)

### IPv4 Resolution After Fix
![IPv4 Resolution](../../07-screenshots/30-dns-resolution-after-fix.png)

### Updated DNS Configuration
![DNS Configuration](../../07-screenshots/33a-dns-client-ipv6-diagnostics.png)

### DNS Suffix Diagnostics
![Suffix Diagnostics](../../07-screenshots/35-dns-suffix-diagnostics.png)

### Final Health Check
![Final Health Check](../../07-screenshots/34a-dns-final-health-check.png)
