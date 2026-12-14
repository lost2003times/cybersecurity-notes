---
topic: Authentication
level: Practitioner
time_spent: 20 min
date: 13th December, 2026
---
**Vulnerability:**
This lab's two-factor authentication is vulnerable due to its flawed logic.

**How I Solved it:**
- The credentials to our login is given and the username of the victim is also given.
- So First we log into our account using the 2FA and capture that perfect request.
- The logic was verifying the OTP against the username after the credentials verification.
- So I sent that captured request to the intruder and then changed the verification username to the victims username and then setup the payload to the OTP.

-  
-  

**How to prevent it:**
-