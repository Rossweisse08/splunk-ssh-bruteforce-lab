# SSH Brute Force Detection with Splunk (Lab)

## Summary
On 26 December 2026, the IP address 203.0.113.45 tried to brute force the SSH server. The attack was successful.

## Timeline
- 03:00:01 : first failed login
- 03:13:48 : successful login with the user deploy

## Evidence
I found 180 failed login attempts from 203.0.113.45.
After these attempts, the attacker logged in with the user deploy.

![Splunk results](evidence.png)

Query:

```
source="ssh_lab.log" "203.0.113.45"
| sort 0 -_time
| table _time, _raw
```

## Recommendation
- Block the IP address 203.0.113.45
- Reset the password of the user deploy
- Check what the user deploy did after 03:13:48

*This is a lab exercise with fake data.*
