---
topic: Authentication
level: Apprentice
time_spent: 10 mins
date: 13th December, 2026
---
**Vulnerability:**
This lab's two-factor authentication can be bypassed.

**How I solved it:**
- Two credentials are given, one is mine and the other one is of the victim.   
-  I used my credentials first and logged in and also used the OTP which I received through email and noticed the url change.
-  Then I used the victims credentials and I was asked for the code but I typed in exactly what I saw when i logged in.
```
my-account?id=carlos
```
- Changing this into the url bypassed the 2FA completely and i got into the account.

![](2FA%20simple%20bypass.md_Attachments/Screenshot%20(128).png)

**How to prevent it:**
- The server should not grant the authenticated page just after one factor is being authenticated.
- The fix is that the server must not issue an authenticated session until both factors pass.