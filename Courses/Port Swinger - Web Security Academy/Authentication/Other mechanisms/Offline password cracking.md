---
topic: Authentication
level: Practitioner
time_spent: 20 min
date: 14th December, 2026
---
**Vulnerability:**
This lab stores the user's password hash in a cookie. The lab also contains an XSS vulnerability in the comment functionality. To solve the lab, obtain Carlos's `stay-logged-in` cookie and use it to crack his password.

**How I Solved:**

- The Credentials of one account is given and one username is given.
- We use our credentials and inspect the stay logged in cookie which was generated and it was the same pattern as the last lab.
-  Then it is also mentioned that there is a XSS vulnerability in the comment section so I verify it by this payload first.
```
<script>alert(1)</script>
```
-  This worked so then I wrote the script which would give us the carlos user cookie.
![](Offline%20password%20cracking.md_Attachments/Screenshot%20(146).png)

![](Offline%20password%20cracking.md_Attachments/Screenshot%20(139).png)

- An exploit server was also available for us to use so I have pasted that URL in the script.
![](Offline%20password%20cracking.md_Attachments/Screenshot%20(140).png)

![](Offline%20password%20cracking.md_Attachments/Screenshot%20(141).png)
- We access the log in the exploit server.

![](Offline%20password%20cracking.md_Attachments/Screenshot%202026-12-14%20184510.png)
- We can see the exploitsecret cookie here and there is one more cookie which we need : stay-logged-in.
- We use the decoder in the burp to decode it first.
![](Offline%20password%20cracking.md_Attachments/Screenshot%20(142).png)

- Now we have a hash and we know its the MD5 hash.

![](Offline%20password%20cracking.md_Attachments/Screenshot%20(143).png)

- After decoding the hash we get the password of the user carlos.

![](Offline%20password%20cracking.md_Attachments/Screenshot%20(144).png)

- We have logged in and now we have to delete the account to finish the lab.

![](Offline%20password%20cracking.md_Attachments/Screenshot%20(145).png)

**How to prevent it:**
- The remember-me cookie leaked an unsalted MD5 of the password; stored XSS stole it and it cracked offline where no server defense applies. Fix: random server-side tokens (no password-derived values in cookies), HttpOnly + CSP to stop theft, and argon2/bcrypt with per-user salts so any exposed hash resists offline cracking.