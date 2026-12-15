---
topic: Access Control
level: Practitioner
time_spent: 25 mins
date: 15th December, 2026
---
**Vulnerability:**
This lab implements access controls based partly on the HTTP method of requests.

**How I Solved:**
-  The admin credentials are given to help us understand how it works so we login to the account and check out the admin panel where the users are mentioned and we can change there privileges as an admin. (Upgrade or Downgrade)
-  Then we upgrade and downgrade the account which was given to us wiener:peter.
-  Then we capture that POST request and send it to the repeater.
- Then we login as wiener and capture that request as well, from that request I copied the session cookie and pasted the same one in the POST request we sent to repeater earlier.
![](Method-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(184).png)

![](Method-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(185).png)

- Then we try to upgrade the user with this but we get the response unauthorized.

![](Method-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(186).png)

- So we try to change the method POST to GET.
![](Method-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(187).png)

- Changing the method works and it changed the wiener privileges from normal user to admin.

![](Method-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(188).png)

**How to prevent it:**
- Enforce the same authorization check on every HTTP method and endpoint, don't restrict only POST/one method while leaving GET or an alternative verb unprotected, because an attacker can just switch the method to reach the same privileged action.