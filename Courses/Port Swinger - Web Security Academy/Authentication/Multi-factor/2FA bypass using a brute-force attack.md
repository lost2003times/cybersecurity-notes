---
topic: Authentication
level: Expert
time_spent: 1.5 hours
date: 14th December, 2026
---
**Vulnerability:**
This lab's two-factor authentication is vulnerable to brute-forcing.

**How I Solved it:**
-  The credentials are given carlos:montoya but the 2FA only lets us attempt 2 times and then we are back on the login page.
-  It does not lock us out so we can keep trying.
-  The main issue is that every time it brings us back on the login page, the code changes which makes it difficult to do a 10000 iterations of brute force but still going through them gives us 63per of chance to get the code and then login in that very session.
- I used the python script for this lab as well 

**How to prevent it:**
-