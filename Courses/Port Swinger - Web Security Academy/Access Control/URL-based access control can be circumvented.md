---
topic: Access Control
level: Practitioner
time_spent: 35 mins
date: 15th December, 2026
---
**Vulnerability:**
This website has an unauthenticated admin panel at /admin, but a front-end system has been configured to block external access to that path. However, the back-end application is built on a framework that supports the X-Original-URL header

**How I Solved:**
-  The admin panel information is given in the lab description so I captured the request of admin panel and it gave me access denied as expected.
![](URL-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(176).png)

![](URL-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(177).png)

- Then i removed the admin from the first line and added the X-Original-URL header and I got into the admin panel but I cannot delete it directly.
- So I found this in the admin panel in the response section of the request.

![](URL-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(180).png)

- Then i added the ?username=carlos in the empty place from where I removed the admin earlier and wrote gave this value to the header X-Original-URL:/admin/delete.

![](URL-based%20access%20control%20can%20be%20circumvented.md_Attachments/Screenshot%20(182).png)

This worked and when I reload the page the lab was solved.

**How to prevent it:**
- Enforce access control on the back-end application logic itself, not at a front-end/proxy layer that only inspects the URL because headers like X-Original-URL or X-Rewrite-URL can make the back-end act on a different path than the one the front-end checked.