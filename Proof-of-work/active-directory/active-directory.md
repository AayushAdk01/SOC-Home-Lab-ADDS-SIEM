# Active Directory and DNS Deployment

## Objective
I built a Windows domain to practice centralized identity administration and provide authentication telemetry for my SOC lab.

## Environment
| Component | Configuration |
|---|---|
| Domain | homelab.local |
| Domain controller | ADDS, Windows Server 2022 |
| Controller IP | 10.10.20.7 (static) |
| Gateway | 10.10.20.1 |
| Endpoint | TargetPC, Windows 10 Pro |
| Endpoint IP | 10.10.20.150 (observed DHCP lease) |

## Implementation
I deployed Active Directory Domain Services and DNS on the Windows server, configured the domain and joined TargetPC to it. The controller uses loopback DNS addresses for its local DNS service. TargetPC appears in the Computers container, and an IT organizational unit is visible in Active Directory Users and Computers.

## Verification
I verified the controller's static network configuration and the endpoint's domain membership using PowerShell. DNS Manager shows the forward lookup zone and A records for ADDS and TargetPC. `Get-DnsServerZone` confirms that `homelab.local` and `_msdcs.homelab.local` are AD-integrated primary zones.

| Evidence | Result |
|---|---|
| [Controller network](../Proof-of-work/infrastructure/adds-network-verification.png) | Static IPv4 and local DNS |
| [Endpoint OS and domain](../Proof-of-work/infrastructure/targetpc-os-domain-verification.png) | Windows 10 Pro joined to homelab.local |
| [DNS records](../Proof-of-work/active-directory/dns-forward-lookup-zone.webp) | ADDS and TargetPC A records |
| [DNS zone verification](../Proof-of-work/active-directory/dns-zone-powershell.webp) | AD-integrated zones |
| [Computer object](../Proof-of-work/active-directory/domain-joined-computer.webp) | TargetPC registered in AD |

## SOC and IT support relevance
This environment provides a foundation for monitoring Windows authentication events and investigating account activity. From an IT support perspective, it demonstrates domain membership, DNS configuration and basic directory administration.

## Limitations and lessons learned
The screenshots verify the resulting configuration, not every installation step. This is a single-controller lab; redundancy, detailed Group Policy validation and endpoint DNS resolution testing are not demonstrated by this evidence. Domain membership alone does not establish secure-channel health. That is covered separately in the time synchronization investigation.

[Network architecture](../architecture/network-architecture.md)
