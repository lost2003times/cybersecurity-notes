---
topic: Access Control
level: Apprentice
time_spent: 10 mins
date: 16th December,2026
---
**Vulnerability:**
This lab has a horizontal privilege escalation vulnerability on the user account page.

**How I Solved:**
-  The credentials to the user wiener:peter were given and the victims username was also given.
-  It was told that the user account page has the privilege escalation vulnerability so I logged in using the wiener credentials and the API key for wiener user was given.
-  Then I Changed the Url from id=wiener to id=carlos and the API key to the carlos account was on the page.

![](User%20ID%20controlled%20by%20request%20parameter.md_Attachments/Screenshot%20(189).png)

![](User%20ID%20controlled%20by%20request%20parameter.md_Attachments/Screenshot%20(190).png)

**How to prevent it:**
- Determine whose data to show from the authenticated server-side session, not from a user ID in the request, and still enforce an ownership check on every record access, otherwise anyone can swap the ID to another user's value and read their data (IDOR)  Insecure direct object reference.
