---
topic: Access Control
level: Apprentice
time_spent: 5 mins
date: 16th December,2026
---
**Vulnerability:**
This lab contains an access control vulnerability where sensitive information is leaked in the body of a redirect response.

**How I Solved:**
-  As usual the credentials wiener:peter were given along side the victim carlos username.
- Then I logged in as wiener and the tried to change the account id to carlos and it redirected me to the login page.
-  But I inspected that request in the burp and Found the API for carlos in the response to that request.
- I submitted that API key and the lab was solved.

![](User%20ID%20controlled%20by%20request%20parameter%20with%20data%20leakage%20in%20redirect.md_Attachments/Screenshot%20(195).png)

![](User%20ID%20controlled%20by%20request%20parameter%20with%20data%20leakage%20in%20redirect.md_Attachments/Screenshot%20(196).png)

**How to prevent it:**
- Enforce the ownership check _before_ building the response, and never include another user's data in a response body that redirects. Here the app redirected away but still leaked carlos's API key in the response, so strip/withhold the data entirely rather than relying on the redirect to hide it.