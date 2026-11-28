
# Day 4 — SOC Authentication Log Investigation

## Objective
Investigate SSH authentication events and identify patterns
that may require further security review.

## Evidence
- Total failed login events: 5
- Most frequent source IP: 192.0.2.45
- Failed attempts from that IP: 4
- Successful authentication: Yes
- Successful account: ankan
- Successful login source IP: 192.0.2.80

## Initial Assessment
Repeated failed logins from one source may indicate
password guessing or brute-force activity.

A successful login was also observed, but it originated
from a different IP address. The evidence does not establish
that the successful login was related to the failed attempts.

## Further Investigation
- Verify whether the source IPs and account activity are expected.
- Review timestamps and authentication history.
- Check for suspicious commands or follow-on activity.
- Correlate with other logs and security alerts.

## Conclusion
Potentially suspicious authentication activity requires
further investigation. The available sample log alone is
insufficient to confirm a security incident.

