---
topic: Access Control
level: Apprentice
time_spent: 15 mins
date: 15th December, 2026
---
**Vulnerability:**
This lab has an unprotected admin panel. It's located at an unpredictable location, but the location is disclosed somewhere in the application.

**How I Solved:**
-  I opened the developer tools in the browser and then inspected the home page where I found this : 
![](Unprotected%20admin%20functionality%20with%20unpredictable%20URL.md_Attachments/Screenshot%20(163).png)

- Using this I opened the admin panel.
![](Unprotected%20admin%20functionality%20with%20unpredictable%20URL.md_Attachments/Screenshot%20(164).png)

-  I was supposed to delete the user carlos to solve the lab, So I did. 

![](Unprotected%20admin%20functionality%20with%20unpredictable%20URL.md_Attachments/Screenshot%20(165).png)

**How to prevent it:**
- Put a real server-side check on the admin page so only logged-in admins can use it, and keep its address out of the page's JavaScript, a random, hard-to-guess URL isn't protection, because anything in the front-end code can be read by anyone.
