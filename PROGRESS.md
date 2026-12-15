# SOC Home Lab V1 — Progress tracker

Eight technical documentation phases have been committed, based on local Git output and subsequent commit confirmations. Final repository review and publication remain pending.

| Phase | Status | Documentation |
|---|---|---|
| 1. Infrastructure | Committed | [Architecture](architecture/network-architecture.md) |
| 2. Active Directory and DNS | Committed | [Active Directory](Proof-of-work/active-directory/active-directory.md) |
| 3. Sysmon | Committed | [Sysmon](Proof-of-work/sysmon/sysmon-deployment.md) |
| 4. Splunk | Committed | [Splunk](Proof-of-work/splunk/splunk-deployment.md) |
| 5. Dashboard | Committed | [Dashboard](Proof-of-work/dashboard/dashboard.md) |
| 6. Detection and alerts | Committed | [Detections](Proof-of-work/detections/detections.md) |
| 7. Troubleshooting | Committed | [Case study](troubleshooting/README.md) |
| 8. Security investigation | Committed | [Investigation](Proof-of-work/investigations/authentication-investigation.md) |
| 9. Final review and publication | In progress | [Project overview](README.md) |

## Release checklist

- [x] Technical documentation committed
- [x] Initial inventory reviewed: 48 tracked files, 6.7 MB working directory excluding Git metadata
- [ ] Correct six broken Active Directory links and rerun link validation
- [ ] Standardize dashboard JSON filename and validate syntax
- [ ] Review duplicate evidence and sensitive information, including Git history
- [ ] Commit final README and progress tracker
- [ ] Publish to GitHub and verify rendered documentation

## Follow-up technical work

- Expand detection coverage and evaluate false positives.
- Measure sustained clock stability and ingestion latency.
- Extend investigation and response validation.

These follow-up items are not claims of completed implementation.
