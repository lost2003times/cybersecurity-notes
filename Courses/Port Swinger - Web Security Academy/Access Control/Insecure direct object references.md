---
topic: Access Control
level: Apprentice
time_spent: 15 mins
date: 16th December,2026
---
**Vulnerability:**
This lab stores user chat logs directly on the server's file system, and retrieves them using static URLs.

**How I Solved:**
-  Victims username carlos is given.
- There is a feature called live chat where I can download the transcripts as well so when I downloaded one it was named 2.txt so I went into burp and took that request and sent it to the repeater and changed the file no. to 1.txt and it showed me another chat which contained the password.
-  I logged in using that password and solved the lab.
![](Insecure%20direct%20object%20references.md_Attachments/Screenshot%20(205).png)

![](Insecure%20direct%20object%20references.md_Attachments/Screenshot%20(206).png)

**How to prevent it:**
- Enforce a server-side authorization check that the logged-in user actually owns or is permitted to access the requested object on every reference, never serve a resource just because the client supplied a valid-looking ID or filename, or anyone can swap it to reach another user's data.