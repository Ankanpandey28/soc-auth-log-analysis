
# SSH Authentication Log Analysis

## Overview
This beginner-friendly cybersecurity project analyses a sample SSH authentication log to identify repeated failed login attempts, review successful authentication events, and document potential security indicators.

## Objective
Practise foundational SOC Analyst tasks:
- Filtering authentication events
- Counting failed login attempts
- Grouping events by source IP
- Reviewing successful logins
- Documenting findings without overclaiming

## Tools Used
- macOS Terminal
- grep
- awk
- sort
- uniq

## Dataset
`sample-auth.log` is a small, simulated authentication log created for learning purposes. The IP addresses are documentation-only examples, not evidence of real-world activity.

## Investigation Commands

### Count failed login events
```bash
grep -c "Failed password" sample-auth.log
```

### Extract and count source IPs for failed logins
```bash
grep "Failed password" sample-auth.log | grep -oE 'from ([0-9]{1,3}\.){3}[0-9]{1,3}' | awk '{print $2}' | sort | uniq -c
```

### Review successful authentication events
```bash
grep "Accepted" sample-auth.log
```

## Findings
- Five failed authentication events were present in the sample.
- Four failed attempts came from `192.0.2.45`.
- One failed attempt came from `198.51.100.23`.
- One successful public-key login for `ankan` came from `192.0.2.80`.
- The sample does not show a successful login from either failed-login source IP.

## Security Interpretation
Repeated failed authentication attempts from one source IP may indicate username guessing or brute-force activity. Further investigation would be needed to establish whether the activity was malicious.

## Limitations
This is a simulated learning exercise, not a live security incident or a production SIEM investigation. The dataset is small and does not establish that a compromise occurred.

## Skills Practised
- Authentication log analysis
- Command-line text processing
- Basic security-event triage
- Evidence-based reporting

## Screenshots

### Authentication Log Sample

This screenshot shows the sample SSH authentication logs used in the investigation.

![Authentication Log Sample](screenshots/authentication-log-sample.png)

### Failed Login IP Analysis

This screenshot shows the count of failed login attempts grouped by source IP address.

![Failed Login IP Count](screenshots/failed-login-ip-count.png)


