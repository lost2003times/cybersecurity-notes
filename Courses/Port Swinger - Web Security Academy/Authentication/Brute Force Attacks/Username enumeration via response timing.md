---
topic: Authentication
level: Practitioner
time_spent: 20 min
date: 7th Dec, 2026
---
**Vulnerability:** 
This lab is vulnerable to username enumeration using its response times.

**Given:**
Credentials: weiner:peter
Possible usernames and password lists.

**Method:**
- Started by capturing the login request which was invalid.
- There is a firewall which blocks the ip for 30 mins after 3 failed attempts.
- Sent that login request into the repeater.
- Added this into the script: X-Forwarded-For: 1
- Increasing this number after every request to bypass the firewall.
- Used the given credentials to check the response time and then used a very long password with the correct username to check if there is any change in response times and there was a bit delay with the long password.
- Then sent the same request into the intruder and set up the pitchfork attack, selected the payload positions as such: 

![](Username%20enumeration%20via%20response%20timing.md_Attachments/-20261207.png)

- With that we got the username to be: 'ao'.
![](Username%20enumeration%20via%20response%20timing.md_Attachments/-20261207-1.png)

- It had the max response time and then changed the payload position to the password with the username : ao

![](Username%20enumeration%20via%20response%20timing.md_Attachments/-20261207-2.png)

- 'hunter' was the only one which gave a 302 status and then it was confirmed that the password was 'hunter'.

- To use this credentials, I turned on  the proxy intercept request and then added the "X-Forwarded-For: 432" so we can bypass the firewall and it worked.

![](Username%20enumeration%20via%20response%20timing.md_Attachments/-20261207-3.png)

**How to prevent this:**
- Hash the submitted password with a decoy hash even if the username is invalid, this will result into same response times regardless of the usernames and passwords being used.
- Cap the password length so overly long passwords becomes the invalid input preventing the timing gap with long passwords.
- Rate limiting should be tied to the account not the client header, 'X-Forwarded-For' is be mend with and can be reset by the attacker.