---
topic: Authentication
level: Practitioner
time_spent: 20 min
date: 7th Dec, 2026
---
**Vulnerability:** 
This lab is vulnerable to username enumeration using its response times.

**Given:**
Credentials: weiner:peter
Possible usernames and password lists.

**Method:**
- Started by capturing the login request which was invalid.
- There is a firewall which blocks the ip for 30 mins after 3 failed attempts.
- Sent that login request into the repeater.
- Added this into the script: X-Forwarded-For: 1
- Increasing this number after every request to bypass the firewall.
- Used the given credentials to check the response time and then used a very long password with the correct username to check if there is any change in response times and there was a bit delay with the long password.
- Then sent the same request into the intruder and set up the pinchfork attack, selected the payload positions as such: 
- 

**What I learned:**