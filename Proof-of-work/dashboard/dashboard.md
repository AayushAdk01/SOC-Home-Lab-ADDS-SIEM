# SOC Security Monitoring Dashboard

I built a Splunk Dashboard Studio dashboard to monitor Windows endpoint and domain controller telemetry centrally and practice SOC Tier 1 monitoring.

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

These are illustrative verification searches,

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

## Learnings
While working with the dashboard, I learned that the number of authentication events does not necessarily represent the number of individual users or login sessions. I also learned that a failed logon does not always indicate suspicious activity. Missing source IP addresses and interruptions in log collection can make analysis more difficult. I realized that seeing an event on the dashboard does not necessarily mean an automated alert has been triggered.

## Related documentation
- [Splunk deployment](../splunk/splunk-deployment.md)
- [Sysmon deployment](../sysmon/sysmon-deployment.md)
