# Active Directory and DNS Deployment

I built a Windows domain to practice centralized identity administration and provide authentication telemetry for my SOC lab.

| Component | Configuration |
|---|---|
| Domain | homelab.local |
| Domain controller | ADDS, Windows Server 2022 |
| Controller IP | 10.10.20.7 (static) |
| Gateway | 10.10.20.1 |
| Endpoint | TargetPC, Windows 10 Pro |
| Endpoint IP | 10.10.20.150 (observed DHCP lease) |

I deployed Active Directory Domain Services and DNS on the Windows server, configured the domain and joined TargetPC to it. The controller uses loopback DNS addresses for its local DNS service. TargetPC appears in the Computers container, and an IT organizational unit is visible in Active Directory Users and Computers. I verified the controller's static network configuration and the endpoint's domain membership using PowerShell. DNS Manager shows the forward lookup zone and A records for ADDS and TargetPC. `Get-DnsServerZone` confirms that `homelab.local` and `_msdcs.homelab.local` are AD-integrated primary zones.

| Evidence | Result |
|---|---|
| [Controller network](../infrastructure/adds-network-verification.png) | Static IPv4 and local DNS |
| [Endpoint OS and domain](../infrastructure/targetpc-os-domain-verification.png) | Windows 10 Pro joined to homelab.local |
| [DNS records](dns-forward-lookup-zone.webp) | ADDS and TargetPC A records |
| [DNS zone verification](dns-zone-powershell.webp) | AD-integrated zones |
| [Computer object](domain-joined-computer.webp) | TargetPC registered in AD |

## Learnings
Building this environment helped me understand how Active Directory and DNS work together, how computers join a domain, and how Windows authentication events can be collected for security monitoring. I also gained some practical experience with basic directory administration and domain management, which are useful skills for both SOC and IT support roles.
The screenshots show my working configurations. Since I used only one domain controller, I have not yet explored redundancy, detailed Group Policy configuration, or endpoint DNS resolution testing. I also learned that successfully joining a domain does not necessarily mean the secure channel is healthy. I explored this further during my time synchronization troubleshooting.

[Network architecture](../../architecture/network-architecture.md)
