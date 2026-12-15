# Splunk deployment and centralized log ingestion

## Objective
I deployed Splunk Enterprise in my virtual SOC lab to centralize Windows security and system telemetry for monitoring and investigation.

## Environment
| Component | Configuration |
|---|---|
| SIEM | Splunk Enterprise on Ubuntu 24.04.5 LTS |
| Server hostname | wazuh-server (VM name; Splunk is the SIEM documented here) |
| Observed server IP | 10.10.20.189 (DHCP) |
| Windows sources | ADDS and TargetPC |
| Receiving port | TCP 9997 |
| Index | endpoint |

[Server OS and service verification](../infrastructure/splunk-server-verification.png)

## Deployment and collection
I installed Splunk Enterprise on the Ubuntu VM and configured Universal Forwarders on the Windows systems to send telemetry to the central receiver. The observed TargetPC configuration is located under `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`.

The following inputs were enabled and assigned to the `endpoint` index:

| Input | Purpose |
|---|---|
| Application | Application activity and errors |
| Security | Authentication and security auditing |
| System | Operating system and service activity |
| Microsoft-Windows-Sysmon/Operational | Detailed endpoint telemetry (XML rendering enabled) |

![Forwarder input configuration](forwarder-inputs.webp)

## Validation
I checked the running Splunk service using `/opt/splunk/bin/splunk status` and verified centralized telemetry using SPL. A useful coverage check is:

```spl
index=endpoint
| stats count by host source
```

For Sysmon specifically, my December 14 validation returned 601 events over 15 minutes: 522 from ADDS and 79 from TargetPC. [See the existing validation screenshot](../sysmon/splunk-sysmon-validation.webp).

I also inspected a controlled Application event from TargetPC in Splunk to confirm that Windows event data was searchable.

![Windows Application event in Splunk](windows-event-validation.webp)

## Limitations and lessons
The screenshots demonstrate configured inputs and searchable telemetry, not a complete installation transcript. The receiver port was tested during troubleshooting; its configuration and the exact installed Splunk version are not independently captured here. The server address is DHCP-assigned. I do not claim encrypted forwarding or production-grade availability. Clock synchronization and forwarder restart troubleshooting are documented separately. Search results demonstrate event collection, not automated alert delivery.

## Skills demonstrated
Linux service verification, Windows event collection, Universal Forwarder configuration, SIEM indexing, SPL searches and telemetry validation.
