# Network Architecture — SOC Home Lab V1

## Overview

I built a virtual Windows domain and centralized security monitoring environment on an Ubuntu host using QEMU/KVM and Virtual Machine Manager. The lab uses a NAT virtual network and Splunk Enterprise to collect Windows and Sysmon events.

![Network architecture](network-diagram.jpeg)

## Network configuration

| Parameter | Configuration |
|---|---|
| Virtual network | soc-lab |
| Bridge | virbr0 |
| Subnet | 10.10.20.0/24 |
| Gateway | 10.10.20.1 |
| DHCP pool | 10.10.20.128–10.10.20.254 |
| Forwarding | NAT |
| AD domain | homelab.local |

## Systems

| VM name | Role / OS | Observed IP | IP Assignment |
|---|---|---|---|
| win2k22 | ADDS / Windows Server 2022 | 10.10.20.7 | Static |
| win11 | TargetPC / Windows 10 Pro (build 19045) | 10.10.20.150 | DHCP |
| wazuh-server | Splunk / Ubuntu 24.04.5 LTS | 10.10.20.189 | DHCP |
| Kali Linux | Lab testing VM | 10.10.20.250 | Static |



## Data flow

ADDS provides domain and DNS services. TargetPC is joined to homelab.local. Sysmon and Splunk Universal Forwarder on the Windows systems provide telemetry to Splunk's endpoint index. The Ubuntu host provides NAT connectivity through virbr0.

## Verification

I verified the virtual network using `virsh net-dumpxml soc-lab`, `virsh net-dhcp-leases soc-lab`, `virsh list --all` and `ip -4 addr show virbr0`. On the Windows systems I checked IP configuration, DHCP status and domain membership. On the Splunk server I checked its hostname, OS, IP address and running service.

- [Domain controller network verification](../Proof-of-work/infrastructure/adds-network-verification.png)
- [Endpoint OS and domain verification](../Proof-of-work/infrastructure/targetpc-os-domain-verification.png)
- [Splunk server verification](../Proof-of-work/infrastructure/splunk-server-verification.png)

### Evidence

| Evidence | Description |
|---|---|
| [VM Inventory](../Proof-of-work/infrastructure/vm-inventory.txt) | QEMU/KVM virtual machines |
| [Network Configuration](../Proof-of-work/infrastructure/network-config.xml) | Virtual NAT network configuration |
| [DHCP Leases](../Proof-of-work/infrastructure/dhcp-leases.txt) | Assigned VM IP addresses |
| [Network Interface](../Proof-of-work/infrastructure/network-interface.txt) | Virtual bridge verification |
| [Domain Controller](../Proof-of-work/infrastructure/adds-network-verification.png) | Static IP and DNS configuration |
| [Windows Endpoint](../Proof-of-work/infrastructure/targetpc-os-domain-verification.png) | OS and domain membership |
| [Splunk Server](../Proof-of-work/infrastructure/splunk-server-verification.png) | OS, IP address and service status |

## Limitations and future improvements

The NAT network is a lab network, not a production security boundary. The diagram represents logical connectivity.
