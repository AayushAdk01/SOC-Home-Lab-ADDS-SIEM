# My SOC Home Lab — Learning Progress

This repository documents a home lab I built to practice Windows administration and security monitoring. I started with a virtual network and Active Directory, then added Sysmon and Splunk to collect and investigate security events.

## What I've worked on

| Area | What I did |
|---|---|
| Virtual lab | Set up virtual machines and a private network using QEMU/KVM on Ubuntu. |
| Active Directory | Configured a Windows Server domain controller, DNS, and a domain-joined Windows 10 machine. |
| Sysmon | Installed Sysmon on both Windows machines and checked the events in Event Viewer and Splunk. |
| Splunk | Configured Universal Forwarders and collected Windows logs in a central index. |
| Dashboard | Created a dashboard to monitor events, authentication activity, and reporting hosts. |
| Detection | Built a scheduled Splunk alert for repeated failed logons and checked its trigger history. |
| Troubleshooting | Investigated missing recent events and found a time synchronization problem. |
| Investigation | Examined failed authentication events and documented what the evidence did and didn't show. |

## A problem I learned from

One of the most useful parts of this project was troubleshooting Windows logs that appeared to be missing from recent Splunk searches.

At first, I suspected the forwarder or network connection. After checking the index and comparing event timestamps, I found that the Windows clocks were about three hours ahead. I corrected the domain time configuration and tested log collection again.

I also found that the raw timestamps still looked different after the clock correction. Restarting the Splunk Universal Forwarder resolved that remaining issue for the new test events.

I documented the investigation in my [troubleshooting notes](troubleshooting/README.md).

## What I want to practice next

- Write and test more Splunk detection queries.
- Learn how to investigate alerts using events from multiple systems.
- Practice more Windows administration and Group Policy.
- Improve my understanding of normal activity versus suspicious activity.
- Continue documenting problems I encounter and how I troubleshoot them.

This is an ongoing learning project. The screenshots and notes show what I was able to test in my own lab, not a production deployment.
