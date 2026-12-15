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

- I noted the token highlighted in the image and then generated a new POST request to change the password where I replaced the token in both the url and the request body and kept the password of my liking.
![](Password%20reset%20poisoning%20via%20middleware.md_Attachments/Screenshot%20(152).png)

- After that I sent the request and then logged in as carlos with the password which i created.
- The lab was solved.
![](Password%20reset%20poisoning%20via%20middleware.md_Attachments/Screenshot%20(153).png)

**How to prevent it:**
- The reset link was built from the attacker-controlled X-Forwarded-Host, so the token was mailed to a link pointing at the attacker. 
- Fix: build links from a fixed server-side domain, never from client-supplied host/forwarding headers, and validate Host against an allowlist.