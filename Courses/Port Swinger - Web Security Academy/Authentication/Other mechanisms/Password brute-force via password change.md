---
topic: Authentication
level: Practitioner
time_spent: 15 mins
date: 15th December, 2026
---
**Vulnerability:**
This lab's password change functionality makes it vulnerable to brute-force attacks.

**How I solved:**
-  The credentials wiener:peter and the username carlos was given along with the possible password list.
-  There is the mechanism to change the password using the current password, if we input the wrong current password twice and the new password and re type new password the same the account locks out but if I put down the different new passwords and the current password is wrong it doesnt lock us out and when its right it displays this message: New passwords do not match.
-  So I captured the POST password change request and then changed the username to carlos and added the payload position at the value of the current password and made sure the new passwords are not the same, also added a grep match to identify the correct password.
![](Password%20brute-force%20via%20password%20change.md_Attachments/Screenshot%20(154).png)



**How to prevent it:**
-