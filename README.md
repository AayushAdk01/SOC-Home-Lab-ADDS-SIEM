# SOC Home Lab — Active Directory & Splunk SIEM

## Project overview

I built this virtualized home lab to develop practical skills in Windows infrastructure administration, centralized security monitoring, detection engineering and incident investigation. The project connects a domain controller and Windows endpoint to a Splunk SIEM, allowing me to practice the workflow from log collection to alert triage and troubleshooting.

## Network architecture

![SOC home lab network architecture](architecture/network-diagram.jpeg)

[Detailed architecture and network configuration](architecture/network-architecture.md)

## Technology stack

| Area | Technologies |
|---|---|
| Virtualization | Ubuntu, QEMU/KVM, Virtual Machine Manager |
| Windows infrastructure | Windows Server 2022, Windows 10 Pro, AD DS, DNS, DHCP |
| Security telemetry | Windows Event Logs, Microsoft Sysmon, Splunk Universal Forwarder |
| SIEM and analysis | Splunk Enterprise, Dashboard Studio, SPL |
| Administration | PowerShell, Linux CLI, Windows Time, Chrony |
| Documentation | Git, Markdown |

## Project documentation

| Phase | Documentation | Outcome |
|---|---|---|
| 1 | [Infrastructure and architecture](architecture/network-architecture.md) | Virtual network and host inventory |
| 2 | [Active Directory and DNS](Proof-of-work/active-directory/active-directory.md) | Domain and endpoint integration |
| 3 | [Sysmon deployment](Proof-of-work/sysmon/sysmon-deployment.md) | Endpoint telemetry collection |
| 4 | [Splunk deployment](Proof-of-work/splunk/splunk-deployment.md) | Centralized Windows log ingestion |
| 5 | [SOC dashboard](Proof-of-work/dashboard/dashboard.md) | Security monitoring visualizations |
| 6 | [Detection engineering](Proof-of-work/detections/detections.md) | Scheduled authentication alerting |
| 7 | [Troubleshooting case study](troubleshooting/README.md) | Timestamp diagnosis and recovery |
| 8 | [Authentication investigation](Proof-of-work/investigations/authentication-investigation.md) | Event triage and analyst assessment |

## SOC monitoring dashboard

![Security monitoring dashboard](Proof-of-work/dashboard/security-overview.webp)

The dashboard summarizes event volume, successful and failed authentication, authentication trends, source addresses and host-level telemetry distribution.

[Dashboard documentation](Proof-of-work/dashboard/dashboard.md) · [Exported dashboard JSON](Proof-of-work/dashboard/soc-dashboard.json)

## Detection and investigation

I implemented a scheduled failed-authentication detection in Splunk and recorded three alert triggers. I also examined Windows Security Event ID 4625 to identify relevant account, host, source and authentication fields. A failed logon is evidence of an authentication failure, not proof of successful compromise.

[Detection documentation](Proof-of-work/detections/detections.md) · [Investigation case study](Proof-of-work/investigations/authentication-investigation.md)

## Troubleshooting highlight

When recent Windows events stopped appearing in normal Splunk searches, I investigated connectivity, forwarder configuration, indexing and event timestamps. Comparing event time with indexing time revealed a clock discrepancy of approximately three hours. I corrected the domain time hierarchy and Linux time synchronization, then validated recovery using a controlled Application event. The case study also documents follow-up investigation of raw timestamp formatting and the forwarder restart.

[Read the troubleshooting case study](troubleshooting/README.md)

## Skills demonstrated

- **SOC analysis:** Windows security event interpretation, SPL searches, dashboard monitoring, alert validation and initial triage.
- **IT infrastructure:** virtual networking, domain integration, DNS, Windows services and time synchronization.
- **SIEM administration:** forwarder configuration, centralized log ingestion and telemetry verification.
- **Problem-solving:** hypothesis testing, root cause analysis, remediation validation and technical documentation.

## Limitations and future improvements

This is a learning environment, not a production SOC. Future work includes expanding detection coverage, tuning false positives, measuring long-term ingestion reliability and validating additional incident response workflows. The documented authentication investigation does not establish successful unauthorized access.

## Project scope and status

All testing was performed in my own controlled virtual lab for educational and defensive security purposes. See [project progress](PROGRESS.md) for implementation and publication status.
