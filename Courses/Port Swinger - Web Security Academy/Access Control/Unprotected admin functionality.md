---
topic: Access Control
level: Apprentice
time_spent: 5 mins
date: 15th December, 2026
---
**Vulnerability:**
This lab has an unprotected admin panel.

**How I solved:**
-  It had an unprotected admin panel so i added /robots.txt in the url and this is what it showed.
![](Unprotected%20admin%20functionality.md_Attachments/Screenshot%20(159).png)

- Then I added administrator-panel in the url and this is what it opened the admin panel for me .
![](Unprotected%20admin%20functionality.md_Attachments/-20261215.png)
-   And then I deleted the carlos user to solve the lab.
![](Unprotected%20admin%20functionality.md_Attachments/Screenshot%20(160).png)


**How to prevent it:**
- Protect the admin page with a proper server-side check that only lets logged-in admins use it, instead of just hiding its address because anything hidden in robots.txt or an unlinked URL can still be found and used by anyone.