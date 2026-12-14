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
![](2FA%20broken%20logic.md_Attachments/Screenshot%20(131).png)

- As I dont have the burp suite professional license, the attack was throttling a lot and there was 10000 request to go through which would have taken days, so I wrote a python script which worked flawlessly and gave the output in mins.

![](2FA%20broken%20logic.md_Attachments/Screenshot%20(130).png)



**How to prevent it:**
-