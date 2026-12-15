# Failed Authentication Detection in Splunk

## Objective
I configured a scheduled detection to identify repeated Windows authentication failures in my isolated SOC home lab. This builds on the centralized Windows Security log collection and dashboard monitoring from earlier phases.

## Detection logic
The original saved search is preserved in [failed-authentication.spl](failed-authentication.spl).

```spl
index=endpoint EventCode=4625
| bin _time span=5m
| stats count as failures by _time host Source_Network_Address
| where failures >= 5
| sort - failures
```

The search selects Windows failed-logon events (4625), groups them into time buckets by destination host and source network address, counts failures, filters qualifying groups and sorts them by count.

## Saved alert configuration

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

## Validation
The alert history shows three recorded triggers on December 14, 2026 (EST): 15:35, 16:20 and 16:25. This verifies scheduled alert triggering, not the accuracy of every classification.

![Alert trigger history](alert-trigger-history.webp)

A representative underlying Windows Security event shows EventCode 4625, TargetPC, an internal lab source address, NTLM, Audit Failure and Logon Type 3 (network). The failure reason is unknown user name or bad password. The screenshot is raw event evidence, not the aggregated alert result; the exact aggregate count and linkage to a particular trigger were not independently established.

![Underlying security event](failed-authentication-event.webp)

## Analyst triage and limitations
I would review the source, destination, account, failure reason and surrounding authentication events, check whether activity is expected, and document findings before escalating. Repeated failures may also result from mistyped credentials, stale service credentials or misconfigured applications. Failed authentication alone does not prove compromise or an established remote desktop session. The detection depends on accurate timestamps, timely ingestion and populated source-address fields. Production tuning and false-positive measurement remain future work.

## Lessons learned
This phase helped me distinguish event collection, detection logic and scheduled alerting. I learned to verify saved configuration and trigger history separately, and to avoid treating every alert as a confirmed incident.
