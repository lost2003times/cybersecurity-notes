---
topic: Authentication
level: Practitioner
time_spent: 25 mins
date: 15th December, 2026
---
**Vulnerability:**
This lab is vulnerable to password reset poisoning.

**How I Solved:**
-  The credentials wiener:peter was given and the victims username:carlos was also given, along with that an exploit server was also available for use.
- First I captured the POST forget password request sent for wiener and then noticed that the X-Forwared-Host: can be used so i noted the exploit server url and pasted it, then I changed the username to carlos and then he clicked it which was clearly visible in the access log of exploit server.
![](Password%20reset%20poisoning%20via%20middleware.md_Attachments/Screenshot%20(150).png)

![](Password%20reset%20poisoning%20via%20middleware.md_Attachments/Screenshot%20(151).png)

-  

**How to prevent it:**
-