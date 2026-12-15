---
topic: Access Control
level: Apprentice
time_spent: 20 min
date: 15th December, 2026
---
**Vulnerability:**
This lab has an admin panel at `/admin`, which identifies administrators using a forgeable cookie.

**How I Solved:**
-  The credentials wiener:peter is given, and the admin panel is restricted to the administrator only.
![](User%20role%20controlled%20by%20request%20parameter.md_Attachments/Screenshot%20(166).png)

- Then I login using the given credentials and then turn the intercept on in the burp and when I login again i change the admin=false to admin=true and after logging in this panel was available.
![](User%20role%20controlled%20by%20request%20parameter.md_Attachments/Screenshot%20(168).png)

- I kept the intercept on and kept changing the admin value to true for each of the request which led me to the admin panel.
![](User%20role%20controlled%20by%20request%20parameter.md_Attachments/Screenshot%20(169).png)

- Then I deleted the user wiener and the user carlos both of them and for that as well I was changing the  admin value from false to true.
![](User%20role%20controlled%20by%20request%20parameter.md_Attachments/Screenshot%20(170).png)

- This solved the lab for me.

**How to prevent it:**
- Determine a user's role from their server-side session or account record, never from a cookie or request parameter the client can edit otherwise anyone can just set Admin=true and grant themselves access.