# Sysmon Deployment and Telemetry Validation

I deployed Sysmon on my Windows Server 2022 domain controller (ADDS) and Windows 10 Pro endpoint (TargetPC) to collect detailed system activity for centralized security monitoring in Splunk.
used the same configuration on both systems, sourced from [Olaf Hartong's Sysmon Modular](https://github.com/olafhartong/sysmon-modular). I did not author the upstream rules.

On TargetPC, I verified the running service and inspected the active configuration in an elevated PowerShell session:

```powershell
Get-Service Sysmon64
Get-CimInstance Win32_Service -Filter "Name='Sysmon64'" | Select-Object Name, State, PathName
C:\Windows\Sysmon64.exe -c
```

The output showed Sysmon v15.22, configuration schema 4.90, network connection and image loading monitoring enabled, and SHA1, MD5, SHA256 and IMPHASH configured. DNS lookup and CRL checking were disabled in the displayed configuration.
![Active configuration](sysmon-active-configuration.webp)

## Local telemetry verification
I checked Event Viewer under Applications and Services Logs > Microsoft > Windows > Sysmon > Operational. The domain controller displayed process creation (ID 1), network connections (ID 3), image loading (ID 7) and registry value activity (ID 13). TargetPC showed a running Sysmon64 service and populated Operational log, including a network connection event.

![ADDS events](adds-sysmon-events.webp)

![TargetPC events](targetpc-sysmon-events.webp)

## Centralized telemetry validation
I used this Splunk search to verify that Sysmon events from both hosts reached the endpoint index:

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

# Findings and limitations
After installing Sysmon, I verified that both Windows machines were generating events locally and that those events were reaching Splunk. I used the same Sysmon configuration on both machines, although I only included the active configuration screenshot from TargetPC and did not compare their configuration hashes.
The event counts shown in Splunk represent a specific time period. I have not yet tested whether all expected events are being collected or measured how long they take to reach Splunk.
While reviewing Sysmon events, I also learned that a rule name or label does not necessarily indicate malicious activity. I need to examine the event details and surrounding activity before reaching a conclusion.
I have documented detection rules and timestamp troubleshooting separately.
# Skills developed
Through this setup, I gained practical experience in:
- Installing and configuring Sysmon on Windows systems.
- Verifying Windows services using PowerShell.
- Exploring Sysmon events through Event Viewer.
- Working with community-maintained Sysmon configurations.
- Searching and verifying Sysmon events in Splunk.
- Understanding the role of endpoint telemetry in security monitoring.
