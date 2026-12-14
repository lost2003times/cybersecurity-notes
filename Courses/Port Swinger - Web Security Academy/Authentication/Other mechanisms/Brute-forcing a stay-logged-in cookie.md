---
topic: Authentication
level: Practitioner
time_spent: 1.5 hours
date: 14th December, 2026
---
**Vulnerability:**
This lab allows users to stay logged in even after they close their browser session. The cookie used to provide this functionality is vulnerable to brute-forcing.

**How I Solved:**
-  The credentials for our use is given and the victims username is given. 
-  We start by logging to the given credentials and selecting the option to stay logged in and then capture that request in the burp and then we check the inspector where we find out about the cookie it saved.
-  Its the username:(then something), it seems like the username and the password but seems like its been hashed and it looks like a MD5 hash so we go with it and the entire thing is encoded in base64.
- Then we send that request to the intruder and then we verify our claims by using the known credentials to l

**How to prevent it:**
-