# Sysmon Deployment and Telemetry Validation

## Objective
I deployed Sysmon on my Windows Server 2022 domain controller (ADDS) and Windows 10 Pro endpoint (TargetPC) to collect detailed system activity for centralized security monitoring in Splunk.

## Configuration
I used the same configuration on both systems, sourced from [Olaf Hartong's Sysmon Modular](https://github.com/olafhartong/sysmon-modular). I did not author the upstream rules. The exact upstream revision and original XML are not included in this evidence package.

On TargetPC, I verified the running service and inspected the active configuration in an elevated PowerShell session:

```powershell
Get-Service Sysmon64
Get-CimInstance Win32_Service -Filter "Name='Sysmon64'" | Select-Object Name, State, PathName
C:\Windows\Sysmon64.exe -c
```

The output showed Sysmon v15.22, configuration schema 4.90, network connection and image loading monitoring enabled, and SHA1, MD5, SHA256 and IMPHASH configured. DNS lookup and CRL checking were disabled in the displayed configuration. These settings do not establish that every possible event is collected.

![Active configuration](sysmon-active-configuration.webp)

## Local telemetry verification
I checked Event Viewer under Applications and Services Logs > Microsoft > Windows > Sysmon > Operational. The domain controller displayed process creation (ID 1), network connections (ID 3), image loading (ID 7) and registry value activity (ID 13). TargetPC showed a running Sysmon64 service and populated Operational log, including a network connection event.

![ADDS events](adds-sysmon-events.webp)

![TargetPC events](targetpc-sysmon-events.webp)

## Centralized telemetry validation
I used the following Splunk search to verify that Sysmon events from both hosts reached the endpoint index:

```spl
index=endpoint source="*Sysmon*"
| stats count as events by host
```

On December 14, 2026, the displayed 15-minute search window (5:12:02 PM to 5:27:02 PM) returned:

| Host | Events |
|---|---:|
| ADDS | 522 |
| TargetPC | 79 |
| Total | 601 |

![Splunk validation](splunk-sysmon-validation.webp)

## Findings and limitations
The evidence confirms local event generation and searchable centralized telemetry from both Windows hosts. The active configuration screenshot is from TargetPC; identical configuration on ADDS is based on my deployment account, not an independent configuration hash comparison. The event counts are a point-in-time observation, not a completeness or latency measurement. A rule label is not by itself proof of malicious activity. Detection and timestamp troubleshooting are documented separately.

## Skills demonstrated
Windows endpoint monitoring, PowerShell service verification, Event Viewer analysis, third-party configuration attribution and Splunk telemetry validation.
