---
topic: Authentication
level: Practitioner
time_spent: 20 mins
date: 7th Dec, 2026
---
**Vulnerability:** 
This lab is vulnerable due to a logic flaw in its password brute-force protection.

**Given:**
- Your credentials: `wiener:peter`
- Victim's username: `carlos`

**Method:**
- After every unsuccessful attempt the IP was being blocked but if the login credentials are correct then it does not affect.
- So I created the payloads where after every try the known credentials will be used so while brute forcing the IP does not get blocked.
- Used the pitchfork attack, selected the username and password as the payload position.
- It worked as I expected and the IP did not get blocked.
- Used the intruder for the attack.

![](Broken%20brute-force%20protection,%20IP%20block.md_Attachments/Screenshot%20(122).png)

![](Broken%20brute-force%20protection,%20IP%20block.md_Attachments/Screenshot%20(123).png)

![](Broken%20brute-force%20protection,%20IP%20block.md_Attachments/Screenshot%20(124).png)

**How to prevent:**
- The given information does makes it easy to login and doing brute force but that was also possible because there was a design flaw where after every successful login the attempt counter resets. 
- The counter should not reset after a successful login, lock should be per account not per ip and add rate limiting plus MFA.
