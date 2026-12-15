# Splunk deployment and centralized log ingestion

I deployed Splunk Enterprise in my virtual SOC lab to centralize Windows security and system telemetry for monitoring and investigation.

| Component | Configuration |
|---|---|
| SIEM | Splunk Enterprise on Ubuntu 24.04.5 LTS |
| Server hostname | wazuh-server (I used existing wazuh server as a Splunk Server for this lab) |
| Observed server IP | 10.10.20.189 (DHCP) |
| Windows sources | ADDS and TargetPC |
| Receiving port | TCP 9997 |
| Index | endpoint |

[Server OS and service verification](../infrastructure/splunk-server-verification.png)

I installed Splunk Enterprise on the Ubuntu VM and configured Universal Forwarders on the Windows systems to send telemetry to the central receiver. The observed TargetPC configuration is located under `C:\Program Files\SplunkUniversalForwarder\etc\system\local\inputs.conf`.

Application, System, Security and Sysmon/Operational inputs were enabled and assigned to the `endpoint' index inside inputs.conf file.

![Forwarder input configuration](forwarder-inputs.webp)

I checked the running Splunk service using `/opt/splunk/bin/splunk status` and verified centralized telemetry using SPL

For Sysmon specifically, my December 14 validation returned 601 events over 15 minutes: 522 from ADDS and 79 from TargetPC. [See the existing validation screenshot](../sysmon/splunk-sysmon-validation.webp).

I also inspected a controlled Application event from TargetPC in Splunk to confirm that Windows event data was searchable.

![Windows Application event in Splunk](windows-event-validation.webp)

# Limitations and lessons
The screenshots show how I configured the Windows log inputs and verified that events were reaching Splunk, rather than documenting every installation step. Although I tested the receiving port during troubleshooting, I did not include its configuration or the installed Splunk version in this documentation.

My Splunk server currently uses a DHCP-assigned IP address, and I have not yet explored encrypted log forwarding or high availability.

During this setup, I learned that successfully collecting logs does not necessarily mean automated alerts are working. I also encountered time synchronization and forwarder issues, which I documented separately in my troubleshooting notes.

# Skills developed
Through this setup, I gained practical experience in:
- Managing and verifying Linux services.
- Configuring Splunk Universal Forwarders.
- Collecting Windows and Sysmon event logs.
- Understanding Splunk indexes and centralized log collection.
- Writing basic SPL queries.
- Verifying that logs from different systems are reaching Splunk.
