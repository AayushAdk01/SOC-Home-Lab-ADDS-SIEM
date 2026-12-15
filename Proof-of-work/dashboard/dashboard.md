# SOC Security Monitoring Dashboard

## Objective
I built a Splunk Dashboard Studio dashboard to monitor Windows endpoint and domain controller telemetry centrally and practice SOC Tier 1 monitoring.

## Implementation
The dashboard uses the `endpoint` index, a shared time range (last 24 hours by default), and six panels. The dashboard screenshot shows the implemented layout.

| Panel | Purpose |
|---|---|
| Total Events | Monitor overall ingestion volume |
| Successful Logons | Count Windows Security Event ID 4624 |
| Failed Logons | Count Windows Security Event ID 4625 |
| Authentication Activity Over Time | Compare authentication trends in 15-minute intervals |
| Top Failed Logon IPs | Summarize failed authentication by source address |
| Events Distributed by Hosts | Compare telemetry volume across reporting hosts |

## Evidence and validation
![Implemented dashboard](security-overview.webp)

The captured last-24-hours view displays 8,884 total events, 520 successful logon events and 15 failed logon events. These are historical snapshot values, not current measurements. The lower panels show source-address and host distributions. Some panels were refreshing when the screenshot was captured.

## Example verification searches
These are illustrative verification searches, not an exact export of the original dashboard source.

```spl
index=endpoint | stats count
```

```spl
index=endpoint EventCode=4624 | stats count
```

```spl
index=endpoint EventCode=4625 | stats count
```

```spl
index=endpoint (EventCode=4624 OR EventCode=4625)
| timechart span=15m count by EventCode
```

```spl
index=endpoint EventCode=4625
| stats count as failures by Source_Network_Address
| sort - failures
| head 10
```

```spl
index=endpoint | stats count as events by host
```

## Limitations and lessons learned
Authentication events are not necessarily unique users or interactive sessions. A failed logon alone does not establish malicious activity. Missing source addresses and ingestion interruptions can affect interpretation. Dashboard visualization is not proof that an automated alert fired.

The original Dashboard Studio JSON must be exported separately and preserved unchanged. A previously noted host-count alias typo (`ecents`) should be reviewed in a separate revision rather than silently changing the original export.

## Related documentation
- [Splunk deployment](../splunk/splunk-deployment.md)
- [Sysmon deployment](../sysmon/sysmon-deployment.md)
