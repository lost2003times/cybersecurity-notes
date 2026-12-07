---
topic: Authentication
level: Apprentice
time_spent: 20 mins
date: 1st Dec, 2026
---
**Vulnerability:** 
This lab is subtly vulnerable to username enumeration and password brute-force attacks.

- As we have solved in the earlier lab, this has the same start where, i get the login http request and then i sent it to the intruder.
- Again the possible passwords and usernames are given.
- The only change is that this time i m grepping the "Invalid username or password." for the username where, when the username is correct it shows "Invalid username or password".

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201.png)

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201-1.png)

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201-2.png)

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201-3.png)

- And just like that we have found the username of the account which is "ansible".

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201-4.png)

- This time I have changed the grep match to "Invalid username or password"
- The only difference is the period '.' in both the messages.

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201-5.png)

- And the password we found is : princess
- Used both the credentials on the login page and it worked.

![](Username%20enumeration%20via%20subtly%20different%20responses.md_Attachments/-20261201-6.png)

**How to prevent:**
- The output should stay the same even if the username is correct but the password is wrong. There should not be any difference in the Invalid inputs.