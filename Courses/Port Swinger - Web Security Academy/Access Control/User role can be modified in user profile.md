---
topic: Access Control
level: Apprentice
time_spent: 25 mins
date: 15th December, 2026
---
**Vulnerability:**
This lab has an admin panel at `/admin`. It's only accessible to logged-in users with a `roleid` of 2.

**How I Solved:**
-  The credentials wiener:peter is given and what can get us the admin privilege is also given.
- Now I just explore all the requests in the burp proxy looking for this roleid parameter but I couldnt find any until I checked the update email feature where we can see the roleid: 1 in the response of the update email request.
-  Now I added the "roleid":2 in the request body along with the email update request.
- Earlier I forgot to add a ',' after the email update request and that was causing the 500 Internal server error but then it worked and it gave me the admin panel in my account profile.

![](User%20role%20can%20be%20modified%20in%20user%20profile.md_Attachments/Screenshot%20(175).png)

![](User%20role%20can%20be%20modified%20in%20user%20profile.md_Attachments/Screenshot%20(172).png)

![](User%20role%20can%20be%20modified%20in%20user%20profile.md_Attachments/Screenshot%20(173).png)

![](User%20role%20can%20be%20modified%20in%20user%20profile.md_Attachments/Screenshot%20(174).png)

- From there I deleted the carlos user and solved the lab.
**How to prevent it:**
- Let users edit only the specific fields they're allowed to (like their email) and set roles on the server, never copy request parameters straight onto the user record, or someone can slip in a `roleid` field and make themselves admin.