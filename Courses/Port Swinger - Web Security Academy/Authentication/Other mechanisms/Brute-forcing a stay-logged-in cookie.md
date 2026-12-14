---
topic: Authentication
level: Practitioner
time_spent: 1.5 hours
date: 14th December, 2026
---
**Vulnerability:**
This lab allows users to stay logged in even after they close their browser session. The cookie used to provide this functionality is vulnerable to brute-forcing.

**How I Solved:**
-  The credentials for our use is given and the victims username is given. 
-  We start by logging to the given credentials and selecting the option to stay logged in and then capture that request in the burp and then we check the inspector where we find out about the cookie it saved.
-  Its the username:(then something), it seems like the username and the password but seems like its been hashed and it looks like a MD5 hash so we go with it and the entire thing is encoded in base64.
- Then we send that request to the intruder and then we verify our claims by using the known credentials to login using the payload and the intruder.
- We remove the session cookie and set the payload position to the parameter of the stay-logged-in and put the password:peter into the payload list as we know its correct.
- Now we set the payload setup in this sequence :
  1. hash: MD5
  2. prefix: wiener:
  3. encode: base64
- Also we set up the grep match with "Update email"
- This setup works as per the attack results.
 ![](Brute-forcing%20a%20stay-logged-in%20cookie.md_Attachments/Screenshot%20(133).png)
- Now we do the same for the user carlos.
- We edit the payload list with the given password list, and the prefix to carlos:

![](Brute-forcing%20a%20stay-logged-in%20cookie.md_Attachments/Screenshot%20(136).png)

![](Brute-forcing%20a%20stay-logged-in%20cookie.md_Attachments/Screenshot%20(138).png)
- We got the password and then we select this request and copy the response and open it in another tab where we are inside the account and the lab is solved.

![](Brute-forcing%20a%20stay-logged-in%20cookie.md_Attachments/Screenshot%20(137).png)

**How to prevent it:**
- The remember-me cookie was a deterministic function of the credentials (base64(user:md5(pass))), so it could be constructed and brute-forced offline, hashing didn't help because it was unsalted, fast, and still password-derived. Fix: a random server-side token, never anything derived from the password.