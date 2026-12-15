# Failed Authentication Detection in Splunk

I configured a scheduled detection to identify repeated Windows authentication failures in my isolated SOC home lab. This builds on the centralized Windows Security log collection and dashboard monitoring from earlier phases. The original saved search is preserved in [failed-authentication.spl](failed-authentication.spl).

```spl
index=endpoint EventCode=4625
| bin _time span=5m
| stats count as failures by _time host Source_Network_Address
| where failures >= 5
| sort - failures
```
| Setting | Observed value |
|---|---|
| Name | Multiple Failed Authentication Attempts |
| Enabled | Yes |
| Schedule | `*/5 * * * *` |
| Earliest / latest | `-5m@m` / `@m` |
| Trigger | Number of results greater than zero |
| Action | Add to Triggered Alerts |
| App / permissions | search / private |

![Saved detection configuration](alert-configuration.webp)

The alert history shows three recorded triggers on December 14, 2026 (EST): 15:35, 16:20 and 16:25. This verifies scheduled alert triggering, not the accuracy of every classification.

![Alert trigger history](alert-trigger-history.webp)

A representative underlying Windows Security event shows EventCode 4625, TargetPC, an internal lab source address, NTLM, Audit Failure and Logon Type 3 (network). The failure reason is unknown user name or bad password. The screenshot is raw event evidence, not the aggregated alert result; the exact aggregate count and linkage to a particular trigger were not independently established.

![Underlying security event](failed-authentication-event.webp)


While working on this detection, I learned that repeated failed logons are not always a sign of malicious activity. They can also happen because of incorrect passwords, outdated service credentials or misconfigured applications. Before escalating an alert, I would check the source IP, destination host, user account, failure reason and surrounding authentication events to better understand what happened.
I also realized how important accurate timestamps, timely log collection and available source IP addresses are for reliable detection. I still need more practice with detection tuning and reducing false positives.

# Lessons learned
This part of the project helped me understand the difference between collecting logs, writing detection queries and configuring automated alerts. I learned how to verify whether a scheduled alert was actually triggered by checking its configuration and trigger history. Most importantly, I learned that an alert is something to investigate, not necessarily a confirmed security incident.
