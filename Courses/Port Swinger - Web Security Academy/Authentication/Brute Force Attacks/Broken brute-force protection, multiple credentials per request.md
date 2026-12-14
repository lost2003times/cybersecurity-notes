---
topic: Authentication
level: Expert
time_spent: 10 mins
date: 13th December, 2026
---
**Vulnerability:** 
This lab is vulnerable due to a logic flaw in its brute-force protection.

**How I Solved:**
- The username: carlos was given and with that a list of possible passwords were also given. 
- Captured the login request and sent it to the repeater first, there I saw the credentials were written in JSON so i took the password list and changed it in the JSON format and passed all the password in one list with the username carlos.
- When I sent that request from the repeater I received the 302 status code so i understood that the request has gone through.
![](Broken%20brute-force%20protection,%20multiple%20credentials%20per%20request.md_Attachments/Screenshot%20(126).png)

![](Broken%20brute-force%20protection,%20multiple%20credentials%20per%20request.md_Attachments/Screenshot%202026-12-14%20115650.png)

- After that I copied the url of the repeat request in the browser and pasted it, that solved the lab.

![](Broken%20brute-force%20protection,%20multiple%20credentials%20per%20request.md_Attachments/Screenshot%20(127).png)

**How to prevent:**

- The real fix is server-side input validation forcing one credential per request, the rate limiter was fine, it was just counting requests when it should have been counting guesses.