---
topic: Access Control
level: Apprentice
time_spent: 20 mins
date: 16th December,2026
---
**Vulnerability:**
This lab has a horizontal privilege escalation vulnerability on the user account page, but identifies users with GUIDs.

**How I Solved:**
-  The credentials wiener:peter was given and the victims username carlos was given.
-  The Account id was hidden in the app somewhere so I recon and find out one blog posted by the victim carlos and then I inspect the page where I find the information on the account id.

![](User%20ID%20controlled%20by%20request%20parameter,%20with%20unpredictable%20user%20IDs.md_Attachments/Screenshot%20(191).png)

- I copied the account id and swapped with the account id of wiener in the url and then the carlos' account opened with his API key as well.

![](User%20ID%20controlled%20by%20request%20parameter,%20with%20unpredictable%20user%20IDs.md_Attachments/Screenshot%20(192).png)

![](User%20ID%20controlled%20by%20request%20parameter,%20with%20unpredictable%20user%20IDs.md_Attachments/Screenshot%20(193).png)

- I submitted the API key and the lab was solved.
![](User%20ID%20controlled%20by%20request%20parameter,%20with%20unpredictable%20user%20IDs.md_Attachments/Screenshot%20(194).png)


**How to prevent it:**
- Still enforce a server-side ownership check tying each record to the logged-in user, never rely on the user ID being unguessable, because unpredictable IDs (like GUIDs) still leak through pages, logs, referrers, or other accounts, and once leaked the data is exposed.