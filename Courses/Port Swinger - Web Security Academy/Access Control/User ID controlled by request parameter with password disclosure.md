---
topic: Access Control
level: Apprentice
time_spent: 20 mins
date: 16th December,2026
---
**Vulnerability:**
This lab has user account page that contains the current user's existing password, prefilled in a masked input.

**How I Solved:**
-  The wiener:peter is given and the admin username is administrator, I login as wiener and then change the id to administrator in the url which opened the admin page with the password hidden.

![](User%20ID%20controlled%20by%20request%20parameter%20with%20password%20disclosure.md_Attachments/Screenshot%20(198).png)

- Then I saw the password by inspecting the page.

![](User%20ID%20controlled%20by%20request%20parameter%20with%20password%20disclosure.md_Attachments/Screenshot%20(199).png)

- I logged in as administrator after getting the password 

![](User%20ID%20controlled%20by%20request%20parameter%20with%20password%20disclosure.md_Attachments/Screenshot%20(201).png)

- Then I was able to access the admin panel and from there I deleted the user Carlos and solved the lab.
![](User%20ID%20controlled%20by%20request%20parameter%20with%20password%20disclosure.md_Attachments/Screenshot%20(202).png)

![](User%20ID%20controlled%20by%20request%20parameter%20with%20password%20disclosure.md_Attachments/Screenshot%20(203).png)

**How to prevent it:**
- Enforce a server-side ownership check on the account page, and never send any user's password back in a response, even pre-filled in a masked field because the password field in the page source exposes it in plain text to anyone who can reach that user's profile.