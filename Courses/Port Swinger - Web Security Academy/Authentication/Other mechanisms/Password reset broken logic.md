---
topic: Authentication
level: Apprentice
time_spent: 20 min
date: 15th December, 2026
---
**Vulnerability:**
This lab's password reset functionality is vulnerable.

**How I Solved:**
-  The credential wiener:peter was given and the username carlos was given.
-  We are told the vulnerability so I start the burp and capture all the requests when i m changing the password for the user wiener.
-  I captured the POST forget password reset request and then sent it to the repeater.
- There i removed the value of the token : temp-forgot-password-token=, both from the url and the request body and sent the request and it worked so it was clear that the token is not checked later.
- Leveraging this, I captured another POST request for the password change and then removed the token value from the url and the body and changed the username carlos and put the password which i like and sent the request which went through and gave the 302 status code.
- Then I tried to login as carlos with the password I created and it worked.


**How to prevent it:**
-