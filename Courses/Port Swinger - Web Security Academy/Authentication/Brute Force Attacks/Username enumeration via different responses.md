---
topic: Authentication
level: Apprentice
time_spent: 20 min
date: 1st Dec, 2026
---
**Vulnerability:** 
This lab is vulnerable to username enumeration and password brute-force attacks.

- Captured the http request for the invalid password and username then sent it to intruder in the burp suite and then set the payloads in the place of username.
- The list of possible username was given so selected all of them for the payload and started the sniper attack.
![](Username%20enumeration%20via%20different%20responses.md_Attachments/-20261201.png)

![](Username%20enumeration%20via%20different%20responses.md_Attachments/-20261201-1.png)

![](Username%20enumeration%20via%20different%20responses.md_Attachments/-20261201-2.png)

- By observing the change in the length of the response, I determined that the username is 'adserver'.
- Then in the same http request added the adserver as the username and then set the payload for the password.
- Same as the username, the list for the possible passwords were given so just added that list in the payload simple list and did the same attack.
![](Username%20enumeration%20via%20different%20responses.md_Attachments/-20261201-3.png)

![](Username%20enumeration%20via%20different%20responses.md_Attachments/-20261201-4.png)
- Determining the change in the length response gave away the password which is 'trustno1'.
- Used both the credentials and logged into the account.

![](Username%20enumeration%20via%20different%20responses.md_Attachments/-20261201-5.png)

**How to prevent:**
- The response length should stay the same even if the username is correct but the password is wrong. There should not be any difference in the response time when either of the response is invalid.