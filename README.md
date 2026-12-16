# Cybersecurity Notes

My working notes from learning offensive security: course notes, lab machines I've exploited, and CTF write-ups. I write them in [Obsidian](https://obsidian.md) and sync them here.

## CTF write-ups

| Platform | Machine | Notes |
| --- | --- | --- |
| Hack The Box | Cap | [Cap.md](CTFS/Hack%20the%20box/Cap.md) |
| Hack The Box | Facts | [Facts.md](CTFS/Hack%20the%20box/Facts.md) |
| Hack The Box | Interpreter | [Interpreter.md](CTFS/Hack%20the%20box/Interpreter.md) |
| Hack The Box | Principal | [Principal.md](CTFS/Hack%20the%20box/Principal.md) |
| TryHackMe | RootMe | [Root Me _ TryHackMe.md](CTFS/Root%20Me%20_%20TryHackMe.md) |

Write-ups only cover retired machines, and flags are redacted. Setup notes: [VPN for CTFs](CTFS/Setting%20up%20VPN%20for%20CTFS%20with%20TryHackMe.md).

## Exploited lab machines

Each machine has its scans, findings and the full exploitation path.

- [Academy](Courses/Exploited%20machines/Academy)
- [Black Pearl](Courses/Exploited%20machines/Black%20Pearl)
- [Dev](Courses/Exploited%20machines/Dev)
- [Kioptrix](Courses/Exploited%20machines/Kiotprix)

## Courses

| Course | Topics |
| --- | --- |
| [TCM Security: Practical Ethical Hacking](Courses/TCM%20Practical%20Ethical%20Hacking) | Networking, methodology, information gathering, scanning and enumeration, exploitation, Active Directory attacks and post-compromise |
| [TCM Security: Python for Hackers (101 and 201)](Courses/Python%20for%20hackers) | Python fundamentals, requests, pwntools, brute-forcing and hash cracking projects, OOP, the Windows API, syscalls |
| [Ethical Hacking (Tutedude)](Courses/Ethical%20hacking%20(tutedude)) | Client-side and server-side attacks, Metasploit, password cracking, social engineering, web app attacks |
| [100 Days of Python](Courses/100%20Days%20of%20python) | Daily Python projects, from Caesar cipher and Blackjack to an OOP coffee machine and Snake |

Also useful: [Important sites and search engines](Courses/Important%20Sites%20and%20Search%20Engines%20to%20Know.md).

## PortSwigger Web Security Academy

Lab write-ups from the [Web Security Academy](https://portswigger.net/web-security), done with Burp Suite. Each write-up covers the vulnerability, the payload, the root cause and how to fix it. Some labs also come with a Python (`requests`) exploit script.

| Topic | Labs written up | Progress | Highlights |
| --- | --- | --- | --- |
| [SQL injection](Courses/Port%20Swinger%20-%20Web%20Security%20Academy/SQL%20Injection) | 18 | ✅ Complete | UNION attacks, examining the database, blind SQLi (conditional responses and errors, time delays, out-of-band), filter bypass via XML encoding. [Common fixes](Courses/Port%20Swinger%20-%20Web%20Security%20Academy/SQL%20Injection/Common%20Fixes.md) |
| [Authentication](Courses/Port%20Swinger%20-%20Web%20Security%20Academy/Authentication) | 14 | ✅ Complete | Username enumeration, broken brute-force protection, 2FA bypasses, stay-logged-in cookie brute-force, password reset poisoning. Python brute-force scripts. [Common fixes](Courses/Port%20Swinger%20-%20Web%20Security%20Academy/Authentication/Common%20Fixes.md) |
| [Access control](Courses/Port%20Swinger%20-%20Web%20Security%20Academy/Access%20Control) | 11 | 🔄 In progress | Unprotected admin functions, parameter-based and URL/method-based access control bypasses, IDOR, horizontal-to-vertical privilege escalation |

Up next: finishing access control, then the next server-side topics.

## Notes

- Everything here was done in my own lab, on intentionally vulnerable machines, or on legal training platforms.
- Some notes are rough, because they're written while working through a box.
