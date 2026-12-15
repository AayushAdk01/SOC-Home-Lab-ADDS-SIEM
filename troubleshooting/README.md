# Investigating Missing Windows Event Logs in Splunk

**Active Directory and SIEM homelab | December 11–14, 2026 | Controlled event recovery and timestamp validation verified**

## 1. Overview

While working on my Active Directory and Splunk homelab, I noticed that recent Windows logs were not appearing in Splunk. I initially thought that the forwarder or the Splunk server had stopped working. Instead of reinstalling anything, I investigated each part of the log collection process to find out where the issue was occurring.

The investigation eventually showed that logs were still being indexed, but the Windows system clocks were approximately three hours ahead. I corrected the domain time hierarchy and enabled NTP on the Linux SIEM server. A controlled Application event subsequently appeared in a normal 15-minute search. During follow-up testing, I identified a remaining raw timestamp discrepancy and resolved it by restarting the Universal Forwarder.

## 2. Lab environment

| System | Role |
|---|---|
| Ubuntu physical host | KVM virtualization; NTP already active |
| ADDS (10.10.20.7) | Windows Server, domain controller and PDC Emulator for homelab.local |
| TargetPC | Domain-joined Windows 10 endpoint, Sysmon and Universal Forwarder |
| Splunk (10.10.20.189) | Ubuntu VM, Splunk Enterprise, endpoint index |

## 3. Initial problem and investigation

My normal `index=endpoint` search did not show the expected recent events. I checked connectivity, the receiving port (9997), services, disk space and indexing queues. I also investigated an IOWait warning, but the live measurements did not suggest an active storage bottleneck. These checks helped narrow the investigation rather than proving that every part of the infrastructure was always healthy.

![Index metadata verification](evidence/01-missing-events.png)

I inspected the effective forwarder configuration using `btool` rather than resetting the forwarder credentials:

```powershell
cd 'C:\Program Files\SplunkUniversalForwarder\bin'
.\splunk.exe btool inputs list --debug
.\splunk.exe btool outputs list --debug
```

Application, System, Security and Sysmon inputs were enabled and directed to `endpoint`. This made a disabled input less likely.

## 4. How I discovered the timestamp problem

I checked the index and noticed that events existed even though my recent search did not show them. I expanded the search to include future timestamps:

```spl
index=endpoint earliest=0 latest=+7d
| eval delay_seconds=_indextime-_time
| eval event_time=strftime(_time,"%Y-%m-%d %H:%M:%S %Z")
| eval indexed_time=strftime(_indextime,"%Y-%m-%d %H:%M:%S %Z")
| sort 0 - _indextime
| table host source event_time indexed_time delay_seconds
| head 20
```

![Future-dated events](evidence/02-future-events.png)

**What to look for:** the Sysmon event was recorded at 00:21:31 EST on December 12 but indexed at 21:21:32 EST on December 11. The difference was about -10,799 seconds. Application and Security logs showed the same pattern. The search returned 95,114 events.

`_time` represents the event timestamp and `_indextime` represents when Splunk indexed it. A negative difference of nearly 10,800 seconds means the event was recorded about three hours in the future relative to indexing. This explained why recent searches excluded newly received events.

## 5. Investigating the clocks

On Windows I ran `Get-Date`, `Get-TimeZone`, `(Get-Date).ToUniversalTime()` and `w32tm /query /status`. On Ubuntu I ran `date -u` and `timedatectl`.

![TargetPC clock before remediation](evidence/03-target-clock.png)

TargetPC used Pacific Standard Time (UTC-8), while Ubuntu used Eastern Standard Time (UTC-5). Both displayed roughly the same local time, but their UTC clocks differed by approximately three hours. TargetPC reported Local CMOS Clock and no synchronization. The Splunk VM had inactive NTP, while the physical Ubuntu host reported active synchronization.

Different time zones alone are not a fault. Computers in different time zones can still agree on UTC. The actual problem was that the underlying clocks disagreed.

## 6. Validating the root cause

I checked the domain controller using `netdom query fsmo` and confirmed ADDS held the PDC Emulator role. I then examined its time source and compared it with an external reference:

```powershell
w32tm /query /configuration
w32tm /query /source
w32tm /query /status
w32tm /stripchart /computer:time.windows.com /dataonly /samples:5
```

![DC before remediation](evidence/04-dc-before.png)

**Evidence:** the DC reported Local CMOS Clock and external comparison samples near -10,799.8 seconds. This independently confirmed that the Windows clock was wrong, rather than merely a Splunk display issue.

On TargetPC I checked domain discovery, the secure channel and the difference from ADDS:

```powershell
nltest /dsgetdc:homelab.local
Test-ComputerSecureChannel -Verbose
w32tm /stripchart /computer:ADDS.homelab.local /dataonly /samples:5
```

![Domain checks before remediation](evidence/05-domain-checks.png)

The secure channel returned True and the two Windows clocks agreed within one millisecond. This showed that both machines shared the incorrect time. It does not establish exactly when or how the original clock error started, or prove the endpoint's historical synchronization source.

### Before remediation

```mermaid
flowchart TD
 N[External NTP reference] -. No configured external sync .-> D[ADDS / PDC: local clock, +3 hours]
 D ---|Clocks agree within 1 ms| T[TargetPC: +3 hours]
 H[Ubuntu host: synchronized] --- S[Splunk VM: NTP inactive]
 T -->|Logs forwarded successfully| S
 S --> F[Future timestamps excluded from recent searches]
```

## 7. Planning an organization-level fix

Manually correcting each workstation would not be a reliable solution for an organization. I decided to correct the domain's main time reference first, allow domain members to follow the domain hierarchy, and give the Linux SIEM its own NTP synchronization. I also standardized the Windows display time zone to Eastern Time for easier administration. The timezone change was separate from the actual clock correction.

## 8. Implementing the fix

### 8.1 Domain Controller

```powershell
w32tm /config /manualpeerlist:"time.windows.com,0x8" /syncfromflags:manual /reliable:yes /update
Restart-Service W32Time
w32tm /resync /rediscover
w32tm /query /source
w32tm /query /status
w32tm /query /peers
w32tm /stripchart /computer:time.windows.com /dataonly /samples:5
```

![DC after synchronization](evidence/06-dc-ntp-fixed.png)

The first configuration attempt had a mistyped argument; the corrected command and resync completed successfully. The source changed to `time.windows.com,0x8`, the peer became Active and the DC reported stratum 5. The external comparison samples ranged from about -43.2 ms to +9.4 ms, instead of a three-hour error.

```powershell
Set-TimeZone -Id "Eastern Standard Time"
```

![Timezone standardization](evidence/07-timezone-fixed.png)

The DC displayed Eastern Standard Time (UTC-5). This made local timestamps easier to compare without changing the already corrected UTC clock.

### 8.2 TargetPC

```powershell
w32tm /config /syncfromflags:domhier /update
Restart-Service W32Time
w32tm /resync /rediscover
w32tm /query /source
w32tm /query /status
Set-TimeZone -Id "Eastern Standard Time"
Test-ComputerSecureChannel -Verbose
w32tm /stripchart /computer:ADDS.homelab.local /dataonly /samples:5
```

![TargetPC after remediation](evidence/08-target-fixed.png)

The initial explicit resync reported that no time data was available. However, the subsequent status showed ADDS.homelab.local as the source, stratum 6 and a successful synchronization time. The secure channel returned True. Five comparison samples were approximately 0.32–0.55 ms from ADDS. This confirmed the endpoint had recovered despite the earlier command error.

### 8.3 Ubuntu Splunk server

I installed Chrony and enabled its service to maintain accurate time independently of the Windows domain.

```bash
sudo apt update
sudo apt install chrony -y
sudo systemctl enable --now chrony
chronyc sources -v
chronyc tracking
timedatectl
sudo chronyc makestep
```

![Chrony synchronization](evidence/09-chrony-fixed.png)

The tracking output reported stratum 3 and a system time estimate approximately 2.77 ms slow of NTP time. `timedatectl` reported synchronized: yes and NTP service: active. The makestep command returned `200 OK`. The initial root dispersion was still high, so longer-term accuracy should be checked after Chrony settles.

### After remediation

```mermaid
flowchart TD
 N[External NTP: time.windows.com] --> D[ADDS / PDC: synchronized]
 D -->|Domain time hierarchy| T[TargetPC: synchronized]
 P[External NTP sources] --> S[Ubuntu Splunk: Chrony active]
 H[Ubuntu host: NTP active]
 T -->|Universal Forwarder| S
 S --> R[Controlled event visible in last 15 minutes]
```

## 9. End-to-end recovery test

I created a controlled Application event on TargetPC so that I could identify it in Splunk rather than relying on random background events.

```powershell
eventcreate /T INFORMATION /ID 102 /L APPLICATION /SO SOC-LAB /D "NTP remediation validation test"
```

The command reported SUCCESS. I searched Splunk using:

```spl
index=endpoint earliest=-15m latest=now
"NTP remediation validation test"
```

![Successful Splunk search](evidence/10-splunk-recovery.png)

The search returned one event. The host was TargetPC, the computer name was TargetPC.homelab.local, the source was WinEventLog:Application and EventCode was 102. Splunk displayed the event at 22:31:16.631 on December 11, inside the 22:26:32–22:41:32 search window.

The raw event text displayed 19:31:16.631 while Splunk's Time column displayed 22:31:16.631. This remaining discrepancy was investigated on December 14 (see section 10). The important recovery evidence is that the indexed event timestamp falls inside the normal search window.

## 10. Follow-up investigation: raw timestamps still differed

On December 14, I noticed that although new events were searchable, their raw text still displayed a time three hours behind Splunk’s Time column. I investigated whether this was a clock problem, an indexing delay, or a remaining timezone-formatting issue.

![Remaining timestamp discrepancy](evidence/11-raw-timestamp-discrepancy.png)

The controlled Application event (EventCode 103, RecordNumber 2720) displayed 11:15:25.869 AM in the raw text and 2:15:25.869 PM in Splunk. I compared the same record with its Windows XML UTC timestamp, 19:15:25.869 UTC, which corresponds to 14:15:25.869 EST.

```spl
index=endpoint host=TargetPC RecordNumber=2720
| eval delay=round(_indextime-_time,3)
| eval indexed_time=strftime(_indextime,"%Y-%m-%d %H:%M:%S %z")
| table _time indexed_time delay
```

![Indexing latency verification](evidence/12-indexing-latency.png)

The event was indexed at 14:15:27 EST, approximately 1.131 seconds after its event timestamp. This showed that the indexed timestamp was correct and that this particular event was not experiencing a significant forwarding delay.

### Identifying the missed service restart

I reviewed the earlier remediation and realized that I had restarted Windows Time but had not restarted the Splunk Universal Forwarder after changing the Windows timezone. I suspected the running forwarder was retaining the previous timezone context. This was a working hypothesis, not a direct inspection of the forwarder’s internal state.

On TargetPC, I restarted the forwarder from an elevated PowerShell session:

```powershell
Restart-Service -Name SplunkForwarder
```

I then generated another controlled Application event and searched for it in Splunk.

```spl
index=endpoint host=TargetPC test
```

![Post-restart timestamp validation](evidence/13-forwarder-restart-validation.png)

The new EventCode 103 event displayed 2:42:42.293 PM in both the raw event and the Time column. The matching timestamps supported the hypothesis that the service needed a restart to pick up the timezone change. No separate screenshot of the restart command is included; the evidence shows the discrepancy and the observed recovery.

The original clock error and the remaining raw timestamp discrepancy were distinct issues. The first affected recent search visibility; the second affected raw timestamp presentation even when the indexed time was correct. Historical events were not rewritten.

## 11. Test report

| Test | Observed result | Status |
|---|---|---|
| Future timestamp investigation | About -10,800 s difference | Confirmed fault |
| DC external NTP comparison before | About -10,799.8 s | Failed accuracy |
| DC external synchronization after | Active peer, stratum 5 | Pass |
| DC external comparison after | Absolute sample offsets under 44 ms | Pass |
| TargetPC domain time source | ADDS.homelab.local, stratum 6 | Pass |
| TargetPC/DC comparison | Under 1 ms | Pass |
| Domain secure channel after correction | True | Pass |
| Linux NTP service | Active; synchronized yes | Pass |
| Controlled Application event creation | SUCCESS | Pass |
| Controlled event in recent Splunk search | One matching event, ID 102 | Pass |
| New event indexing latency | Record 2720: approximately 1.131 s | Pass (single sample) |
| Raw timestamp after forwarder restart | Raw and displayed time both 14:42:42.293 | Pass (TargetPC test event) |
| All monitored sources on both Windows hosts | Not separately tested after fix | Pending |
| Long-term clock stability | Not yet measured | Pending |

## 12. Remaining verification

To measure sustained new-event indexing delay and avoid confusing historical future-dated events with fresh ones:

```spl
index=endpoint earliest=0 latest=+1d _index_earliest=-5m _index_latest=now
| eval latency=round(_indextime-_time,3)
| sort 0 - _indextime
| table host source _time _indextime latency
| head 30
```

To check recent sources after generating normal activity on each host:

```spl
index=endpoint earliest=-15m latest=now
| stats count latest(_time) AS last_event by host source
| convert ctime(last_event)
```

Historical events retain their original indexed timestamps. I would document the affected period rather than assume the clock fix rewrites historical data.

## 13. What I learned

This investigation taught me that missing logs do not always mean that forwarding has stopped. Checking the index and comparing event time with indexing time helped me identify a problem that was not obvious from service status alone. I also learned why the PDC Emulator matters and why fixing a central dependency is more effective than manually adjusting individual endpoints.

For a SOC analyst, accurate time is important for scheduled detections, event correlation and incident timelines. For an IT support technician, it also matters for domain authentication and reliable system administration.

The controlled Application log recovery is verified. A single-event indexing latency check and post-restart raw timestamp validation are also verified. Broader source coverage, sustained indexing latency and long-term clock stability remain follow-up tests. I learned to review dependent services after changing system settings and to validate raw timestamps separately from indexed timestamps.
