# Case study: Failed network authentication investigation

## Objective and scope
I investigated Windows authentication telemetry from a controlled exercise in my isolated SOC home lab on December 11, 2026. My objective was to identify failed logons, examine their source and destination, and assess what the evidence could establish. This was a training exercise, not a confirmed real-world compromise.

## Initial triage
I searched the endpoint index for TargetPC over a 15-minute window. The search returned 1,029 events, including 22 events with EventCode 4625 (failed logon) and 14 with EventCode 4624 (successful logon). These are host-wide counts, not counts attributable to a single source or account.

![Endpoint event overview](endpoint-event-overview.webp)

## Event analysis
I examined an expanded Security event to identify the relevant authentication fields.

![Expanded failed logon event](failed-logon-detail.webp)

| Field | Observation |
|---|---|
| EventCode | 4625 |
| Host | TargetPC.homelab.local |
| Account | jsmith |
| Authentication package | NTLM |
| Logon process | NtLmSsp |
| Logon type | 3 (network) |
| Failure reason | Unknown user name or bad password |
| Audit outcome | Failure |

The event identified a source address and workstation consistent with my lab test system. Logon type 3 indicates network authentication; it does not establish an interactive RDP session or successful access.

## Timeline and evidence quality
The overview covers December 11, 23:13:58–23:28:58 as displayed in Splunk. The expanded event displays 23:27:15.687, while its raw text shows 20:27:15.687. This discrepancy limits confidence in absolute timestamp interpretation. I retained both representations rather than silently correcting historical evidence. See the repository troubleshooting case study for the time synchronization investigation.

## Analyst assessment
The evidence confirms failed network authentication during the controlled exercise. The successful logon events in the overview require separate correlation before attributing them to the same account or source. I did not establish successful unauthorized access, account compromise, or impact. The December 14 scheduled alert history is a separate validation exercise and is not proof that an alert fired for this December 11 event.

## Recommended follow-up
In a real investigation I would confirm the source asset and account ownership, correlate successful and failed authentication records, review relevant endpoint and domain controller telemetry, and escalate according to the organization's incident response procedures. I would preserve evidence and document uncertainty before recommending containment.

## Related documentation
- [Detection engineering and automated alerting](../detections/detections.md)
- [Sysmon deployment](../sysmon/sysmon-deployment.md)
- [Splunk deployment](../splunk/splunk-deployment.md)

## Lessons learned
I learned to distinguish event counts from incident counts, examine authentication fields rather than relying on a dashboard alone, and avoid treating a failed logon as proof of compromise. Accurate timestamps are essential for reliable correlation.
