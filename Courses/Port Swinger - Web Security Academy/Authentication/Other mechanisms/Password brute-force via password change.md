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

- The attack was a basic sniper attack using the burp intruder.
- After the attack we hit one payload with the "New passwords do not match".
![](Password%20brute-force%20via%20password%20change.md_Attachments/Screenshot%20(155).png)

- Putting the credentials carlos:andrew got me into the account and the lab was solved.
![](Password%20brute-force%20via%20password%20change.md_Attachments/Screenshot%20(156).png)

**How to prevent it:**
- The change-password page gave different error messages depending on whether the old password was right, so an attacker could tell when they guessed it correctly. It also had no limit on guesses, and it let you aim the request at someone else's account. 
- Fix: show the same error message every time, lock the account after a few wrong tries, and only ever change the password of the person who's actually logged in.