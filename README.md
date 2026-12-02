# Free Cybersecurity Roadmap for Beginners: Day 1 to Day 365

**A structured, free, beginner-friendly path from cybersecurity fundamentals to internship preparation.**

This roadmap is organised into three stages:

- **Days 1–90 — Foundations:** networking, Linux, operating systems, core security, web security, defensive basics and introductory CTFs.
- **Days 91–180 — Specialisation:** choose one track — SOC analyst, web security/VAPT, or penetration testing.
- **Days 181–365 — Career preparation:** build a portfolio, practise CTFs, strengthen certification-level knowledge, complete a major project, prepare for interviews and apply for internships.

> **How to use this repository:** Treat Day 1 as the day you begin, not a fixed calendar date. Complete one daily task, document what you learned, and continue from the next unfinished task if you miss a day.

## Table of contents

- [Roadmap overview](#the-first-90-days-at-a-glance)
- [Main resources](#her-main-resources)
- [Daily rules](#daily-rules)
- [Days 1–90: Foundations](#week-1-days-1-to-7-networking-basics-and-linux-start)
- [Days 91–180: Choose a specialisation](#after-day-90-the-roadmap-to-day-365)
  - [Track A — SOC analyst](#track-a-soc-analyst-part-1-days-92-to-104)
  - [Track B — Web security and VAPT](#track-b-web-security-and-vapt-part-1-days-92-to-104)
  - [Track C — Penetration testing](#track-c-penetration-testing-part-1-days-92-to-104)
- [Days 181–365: Portfolio and internship preparation](#days-181-to-210-portfolio-v1-resume-and-linkedin-all-tracks)
- [Portfolio readiness checklist](#portfolio-readiness-the-14-point-checklist-and-100-point-score)
- [Resume and recruiter templates](#resume-linkedin-and-recruiter-templates)

## Important safety rule

Only test systems you own, local practice applications, or platforms and machines explicitly provided for training (such as TryHackMe, PortSwigger, picoCTF and authorised CTF environments). **Never test a website, network or device without explicit permission.** Do not publish passwords, flags, private keys, tokens or personal data in this repository.

---

Dec 1, 2026 · @Sangamithirai

This free roadmap takes her from complete beginner to internship-ready in 365 days: a strong base in the first 90 days, one specialised track in the next 90, then portfolio, practice, interview preparation and applications. Days 1 to 180 have one clear task and the exact link for every day; Days 181 to 365 are weekly.

## The first 90 days at a glance

| Phase | Days | Goal | Main resources |
| --- | --- | --- | --- |
| 1. Foundations | 1 to 30 | Networking, Linux and computer basics | Professor Messer Network+, OverTheWire Bandit, TryHackMe Pre Security |
| 2. Core skills | 31 to 60 | Linux, Windows, command line, network tools, cryptography, first Python | TryHackMe Cyber Security 101 (first half), Professor Messer Security+, Automate the Boring Stuff |
| 3. Web and defensive basics | 61 to 90 | Web security, OWASP, logs, incident response, first CTFs | PortSwigger Web Security Academy, OverTheWire Natas, TryHackMe Cyber Security 101 (second half), picoCTF |

By Day 90 she should score 24 or more on the handbook's 30-question test and have three write-ups in her GitHub repo. Then she picks a role to specialise in.

## Her main resources

| For | Use only this | Direct link |
| --- | --- | --- |
| Networking | Professor Messer's free Network+ course (N10-009, 87 videos) | Course video index |
| Linux | OverTheWire Bandit | Bandit levels |
| Beginner security | TryHackMe Pre Security path (free rooms) | Pre Security path |
| Packet analysis | Wireshark (free download) | Download Wireshark |
| Python | Automate the Boring Stuff with Python (free online), used from Day 40 | Read online |
| Notes and proof | GitHub (free account) | Sign up |
| Fallback: locked TryHackMe rooms, networking days | Cisco Networking Academy free courses (Networking Basics) | Cisco NetAcad |
| Fallback: locked TryHackMe rooms, web days | OverTheWire Natas | Natas levels |
| Days 84 to 86 and bonus days | picoCTF | picoCTF |

**More resources for Days 31 to 90** (Natas and picoCTF are in the table above):

| For | Use only this | Direct link |
| --- | --- | --- |
| Security vocabulary | Professor Messer's free Security+ course (SY0-701, 121 videos) | Course video index |
| Core security rooms | TryHackMe Cyber Security 101 path (14 modules, 56 rooms) | Cyber Security 101 path |
| Web security labs | PortSwigger Web Security Academy (free account) | Web Security Academy |
| Web testing tool | Burp Suite Community Edition (free) | Download Burp Community |
| Decoding and data | CyberChef (runs in the browser) | Open CyberChef |

## Daily rules

- **Each day = one task below** (about 30 min of learning + one lab, any length). Finish it, tick it, stop or do the bonus.

- **Notes:** after every task, write 5 to 10 lines in her repo on what she did and what confused her.

- **Stuck?** After 20 min, use a hint. After 45 min, read a write-up, then redo the lab from scratch the next day.

- **Missed a day?** Continue from the next unticked task. No catching up.

- **Day 1 = the day she starts.** Each week's second-last day is a longer write-up day and its last day is a review day.

## Week 1 (Days 1 to 7): Networking basics and Linux start

Focus: understand how networks work while starting Bandit. On Windows, she runs Bandit's ssh command in PowerShell or Windows Terminal.

- ☐ **Day 1, setup.** Create the accounts: [GitHub](https://github.com/signup) (then a repo named cybersecurity-notes) and [TryHackMe](https://tryhackme.com/). Learn: [Networking Devices](https://www.professormesser.com/network-plus/n10-009/n10-009-video/networking-devices-n10-009/) (14 min). Lab: Bandit [Level 0](https://overthewire.org/wargames/bandit/bandit0.html), [1](https://overthewire.org/wargames/bandit/bandit1.html), [2](https://overthewire.org/wargames/bandit/bandit2.html), [3](https://overthewire.org/wargames/bandit/bandit3.html).

- ☐ **Day 2.** Learn: [Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-009/n10-009-video/understanding-the-osi-model-n10-009/) (14 min). Lab: Bandit [Level 4](https://overthewire.org/wargames/bandit/bandit4.html), [5](https://overthewire.org/wargames/bandit/bandit5.html), [6](https://overthewire.org/wargames/bandit/bandit6.html).

- ☐ **Day 3.** Learn: [Introduction to IP](https://www.professormesser.com/network-plus/n10-009/n10-009-video/introduction-to-ip-n10-009/) (14 min) and [IPv4 Addressing](https://www.professormesser.com/network-plus/n10-009/n10-009-video/ipv4-addressing-n10-009/) (11 min). Lab: Bandit [Level 7](https://overthewire.org/wargames/bandit/bandit7.html), [8](https://overthewire.org/wargames/bandit/bandit8.html), [9](https://overthewire.org/wargames/bandit/bandit9.html).

- ☐ **Day 4.** Learn: [IPv4 Subnet Masks](https://www.professormesser.com/network-plus/n10-009/n10-009-video/ipv4-subnet-masks-n10-009/) (9 min). Basic idea only, no need to master the maths. Lab: Bandit [Level 10](https://overthewire.org/wargames/bandit/bandit10.html).

- ☐ **Day 5.** Learn: [Common Ports](https://www.professormesser.com/network-plus/n10-009/n10-009-video/common-ports-n10-009/) (20 min). Note down 22, 53, 80 and 443. Lab: Bandit [Level 11](https://overthewire.org/wargames/bandit/bandit11.html).

- ☐ **Day 6, longer day.** Write a one-page "Network basics in my own words" note in her repo. Lab: Bandit [Level 12](https://overthewire.org/wargames/bandit/bandit12.html) (hard, so take her time and use the manual pages).

- ☐ **Day 7, review.** No new material. Explain OSI, IP addresses and ports out loud without notes. Redo Bandit Levels 0 to 5 without looking at old notes.

## Week 2 (Days 8 to 14): Networking in practice and Bandit

Focus: see real traffic with Wireshark and push Bandit toward level 20. Reaching 20 by Day 14 is a target, not a requirement.

- ☐ **Day 8.** Learn: [An Overview of DNS](https://www.professormesser.com/network-plus/n10-009/n10-009-video/an-overview-of-dns-n10-009/) (17 min). Lab: Bandit [Level 13](https://overthewire.org/wargames/bandit/bandit13.html).

- ☐ **Day 9.** Learn: [DHCP](https://www.professormesser.com/network-plus/n10-009/n10-009-video/dhcp-n10-009/) (9 min) and [Network Address Translation](https://www.professormesser.com/network-plus/n10-009/n10-009-video/network-address-translation-n10-009/) (7 min). Lab: Bandit [Level 14](https://overthewire.org/wargames/bandit/bandit14.html) and [15](https://overthewire.org/wargames/bandit/bandit15.html).

- ☐ **Day 10.** Learn: [Command Line Tools](https://www.professormesser.com/network-plus/n10-009/n10-009-video/command-line-tools-n10-009/) (18 min), then try ping and nslookup on her own computer. Lab: Bandit [Level 16](https://overthewire.org/wargames/bandit/bandit16.html).

- ☐ **Day 11.** Learn: [Security Rules](https://www.professormesser.com/network-plus/n10-009/n10-009-video/security-rules-n10-009/) (10 min, firewalls) and [VPNs](https://www.professormesser.com/network-plus/n10-009/n10-009-video/vpns-n10-009/) (7 min). Lab: Bandit [Level 17](https://overthewire.org/wargames/bandit/bandit17.html) and [18](https://overthewire.org/wargames/bandit/bandit18.html).

- ☐ **Day 12.** Learn: [Software Tools](https://www.professormesser.com/network-plus/n10-009/n10-009-video/software-tools-n10-009/) (7 min). Then [download Wireshark](https://www.wireshark.org/download.html), capture 2 minutes of her own traffic while loading a website, and filter by dns and by http. Lab: Bandit [Level 19](https://overthewire.org/wargames/bandit/bandit19.html) and [20](https://overthewire.org/wargames/bandit/bandit20.html).

- ☐ **Day 13, longer day.** Write a one-page "Networking cheat sheet" in her repo (ports, protocols, what DNS and DHCP do). Continue with Bandit [Level 21](https://overthewire.org/wargames/bandit/bandit21.html) if she has energy.

- ☐ **Day 14, review and first self-test.** Answer the networking and Linux questions (1 to 9) from the handbook's 30-question test without searching. Note what she got wrong and revisit those topics.

## Week 3 (Days 15 to 21): TryHackMe Pre Security, computers and operating systems

Focus: the [Pre Security path](https://tryhackme.com/path/outline/beginner) has 7 modules and 31 rooms (about 19 hours), done in order over Days 15 to 30. Each day below names the exact rooms to open. If a room is locked behind a subscription, she skips it and moves on. If too many are locked, she swaps in Cisco Networking Academy's free intro courses for the networking days and OverTheWire Natas for the web days.

- ☐ **Day 15.** Module 1, three short rooms: [Offensive Security Intro](https://tryhackme.com/room/offensivesecurityintro?pathCode=presecurity), [Defensive Security Intro](https://tryhackme.com/room/defensivesecurityintro?pathCode=presecurity), [Careers in Cyber](https://tryhackme.com/room/careersincyber?pathCode=presecurity). Note: what offensive and defensive security mean, in her own words.

- ☐ **Day 16.** Module 2: [Inside a Computer System](https://tryhackme.com/room/insideacomputer?pathCode=presecurity), [Computer Types](https://tryhackme.com/room/computertypes?pathCode=presecurity), [Client-Server Basics](https://tryhackme.com/room/clientserverbasics?pathCode=presecurity).

- ☐ **Day 17.** Module 2 finish: [Virtualisation Basics](https://tryhackme.com/room/virtualisationbasics?pathCode=presecurity), [Cloud Computing Fundamentals](https://tryhackme.com/room/cloudcomputingfundamentals?pathCode=presecurity).

- ☐ **Day 18.** Module 3: [Operating Systems: Introduction](https://tryhackme.com/room/operatingsystemsintroduction?pathCode=presecurity), [Windows Basics](https://tryhackme.com/room/windowsbasics?pathCode=presecurity).

- ☐ **Day 19.** Module 3: [Linux CLI Basics](https://tryhackme.com/room/linuxclibasics?pathCode=presecurity) (quick after Bandit), [Windows CLI Basics](https://tryhackme.com/room/windowsclibasics?pathCode=presecurity).

- ☐ **Day 20, longer day.** Module 3 finish: [Operating System Security](https://tryhackme.com/room/operatingsystemsecurity?pathCode=presecurity). Then write a short write-up in her repo on her favourite room so far: what it taught, what she did, what she would explain to a friend. No answers or flags.

- ☐ **Day 21, review.** No new rooms. Without hints, redo one Bandit level and explain each step out loud. Skim her notes from Days 1 to 20.

## Week 4 (Days 22 to 30): Software, networking and web rooms, then check-in

Focus: finish the Pre Security path at about 2 rooms a day. The networking rooms repeat some of Week 1 and 2, so they should go quickly.

- ☐ **Day 22.** Module 4: [Data Representation](https://tryhackme.com/room/datarepresentation?pathCode=presecurity), [Data Encoding](https://tryhackme.com/room/dataencoding?pathCode=presecurity).

- ☐ **Day 23.** Module 4: [Python: Simple Demo](https://tryhackme.com/room/pythonsimpledemo?pathCode=presecurity), [JavaScript: Simple Demo](https://tryhackme.com/room/javascriptsimpledemo?pathCode=presecurity).

- ☐ **Day 24.** [Database SQL Basics](https://tryhackme.com/room/databasesqlbasics?pathCode=presecurity) (finishes Module 4), then Module 5: [What is Networking?](https://tryhackme.com/room/whatisnetworking?pathCode=presecurity).

- ☐ **Day 25.** Module 5: [Intro to LAN](https://tryhackme.com/room/introtolan?pathCode=presecurity), [OSI Model](https://tryhackme.com/room/osimodelzi?pathCode=presecurity). Compare with her Day 2 notes.

- ☐ **Day 26, longer day.** Module 5: [Packets & Frames](https://tryhackme.com/room/packetsframes?pathCode=presecurity). Then write one more room write-up in her repo and tidy the repo's README: who she is, what she is learning, a link to each note.

- ☐ **Day 27.** [Extending Your Network](https://tryhackme.com/room/extendingyournetwork?pathCode=presecurity) (finishes Module 5), then Module 6: [DNS in Detail](https://tryhackme.com/room/dnsindetail?pathCode=presecurity).

- ☐ **Day 28.** Module 6: [HTTP in Detail](https://tryhackme.com/room/httpindetail?pathCode=presecurity), [How Websites Work](https://tryhackme.com/room/howwebsiteswork?pathCode=presecurity).

- ☐ **Day 29.** [Putting it all together](https://tryhackme.com/room/puttingitalltogether?pathCode=presecurity) (finishes Module 6), then Module 7: [The CIA Triad](https://tryhackme.com/room/theciatriad?pathCode=presecurity).

- ☐ **Day 30, check-in.** Module 7 finish: [Cryptography Concepts](https://tryhackme.com/room/cryptographyconcepts?pathCode=presecurity), [Become a Hacker](https://tryhackme.com/room/becomeahacker?pathCode=presecurity), [Become a Defender](https://tryhackme.com/room/becomeadefender?pathCode=presecurity). Then complete the self-check below. If it is too much for one day, do the self-check the next morning.

## Bonus tasks and 30-day self-check

On days she has extra time, she does one bonus after the day's task, never instead of it.

- Redo yesterday's lab without hints.

- Continue Bandit past level 20.

- Try a free [picoCTF](https://picoctf.org/) General Skills challenge.

- Explain the day's topic to someone else in 2 minutes.

**Day 30 self-check.** She should be able to tick all of these honestly:

- ☐ I can explain OSI, TCP vs UDP, DNS, DHCP and common ports without notes.

- ☐ I can navigate Linux, read and change file permissions, and search files from the command line.

- ☐ I have finished most of the Pre Security path on TryHackMe.

- ☐ My GitHub repo has at least 10 notes and 2 write-ups.

- ☐ I know which area I enjoyed most so far: networking, Linux, web, or scripting.

**Next:** Phase 2 starts on Day 31 below. If any box above is unticked, she repeats that week's review day first and then continues.

## Week 5 (Days 31 to 37): Security basics, Linux and Windows rooms

Phase 2 begins. Each day has a Learn part (one [Security+ video](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/) for vocabulary) and a Lab part (a room from the [Cyber Security 101 path](https://tryhackme.com/path/outline/cybersecurity101)). The path repeats Offensive Security Intro and Defensive Security Intro from Day 15, so she skips those.

- ☐ **Day 31.** Learn: [Security Controls](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-controls-sy0-701/) (12 min) and [The CIA Triad](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/the-cia-triad-sy0-701/) (5 min). Lab: [Search Skills](https://tryhackme.com/room/searchskills?pathCode=cybersecurity101).

- ☐ **Day 32.** Learn: [Authentication, Authorization, and Accounting](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/authentication-authorization-and-accounting-sy0-701/) (9 min). Lab: [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1?pathCode=cybersecurity101).

- ☐ **Day 33.** Learn: [Threat Actors](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/threat-actors-sy0-701/) (10 min). Lab: [Linux Fundamentals Part 2](https://tryhackme.com/room/linuxfundamentalspart2?pathCode=cybersecurity101).

- ☐ **Day 34.** Learn: [Common Threat Vectors](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/common-threat-vectors-sy0-701/) (17 min). Lab: [Linux Fundamentals Part 3](https://tryhackme.com/room/linuxfundamentalspart3?pathCode=cybersecurity101).

- ☐ **Day 35.** Learn: [Phishing](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/phishing-sy0-701/) (7 min) and [Impersonation](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/impersonation-sy0-701/) (6 min). Lab: [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx?pathCode=cybersecurity101) and [Windows Fundamentals 2](https://tryhackme.com/room/windowsfundamentals2x0x?pathCode=cybersecurity101).

- ☐ **Day 36, longer day.** Lab: [Windows Fundamentals 3](https://tryhackme.com/room/windowsfundamentals3xzx?pathCode=cybersecurity101). Then write a one-page "Linux and Windows cheat sheet" in her repo: ten Linux commands she uses, and where Windows keeps users, permissions and logs.

- ☐ **Day 37, review.** No new rooms. Redo Bandit [Level 10](https://overthewire.org/wargames/bandit/bandit10.html), [11](https://overthewire.org/wargames/bandit/bandit11.html) and [12](https://overthewire.org/wargames/bandit/bandit12.html) without notes, and answer handbook questions 6 to 9 (Linux and Windows) from memory.

## Week 6 (Days 38 to 44): Active Directory, command line and first Python

Focus: finish the OS and command-line modules, then write her first useful script. For Python she reads [Automate the Boring Stuff, 3rd edition](https://automatetheboringstuff.com/3e/) and types every example herself.

- ☐ **Day 38.** Learn: [Password Attacks](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/password-attacks-sy0-701/) (7 min) and [Password Security](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/password-security-sy0-701/) (6 min). Lab: [Active Directory Basics](https://tryhackme.com/room/winadbasics?pathCode=cybersecurity101).

- ☐ **Day 39.** Learn: [Scripting and Automation](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/scripting-and-automation-sy0-701/) (8 min). Lab: [Windows Command Line](https://tryhackme.com/room/windowscommandline?pathCode=cybersecurity101).

- ☐ **Day 40.** Learn: [Chapter 1, Python Basics](https://automatetheboringstuff.com/3e/chapter1.html). Lab: [Windows PowerShell](https://tryhackme.com/room/windowspowershell?pathCode=cybersecurity101).

- ☐ **Day 41.** Learn: [Chapter 2, if-else and Flow Control](https://automatetheboringstuff.com/3e/chapter2.html). Lab: [Linux Shells](https://tryhackme.com/room/linuxshells?pathCode=cybersecurity101).

- ☐ **Day 42.** Learn: [Chapter 3, Loops](https://automatetheboringstuff.com/3e/chapter3.html). Lab: Bandit [Level 21](https://overthewire.org/wargames/bandit/bandit21.html) and [22](https://overthewire.org/wargames/bandit/bandit22.html).

- ☐ **Day 43, longer day.** Learn: [Chapter 4, Functions](https://automatetheboringstuff.com/3e/chapter4.html). Project: write a Python script that reads a text file of made-up log lines and counts how many contain the word "failed". Save it in her repo with a short README.

- ☐ **Day 44, review.** No new material. Re-run her script on a new log file she makes herself, and answer handbook questions 10 to 14 (security fundamentals) from memory.

## Week 7 (Days 45 to 51): Networking rooms and tools

Focus: the networking module of Cyber Security 101, plus Wireshark, tcpdump and Nmap. Safety rule for Nmap: she scans only the machine TryHackMe provides in the room, never a network or device she does not own or have permission to test.

- ☐ **Day 45.** Learn: [Secure Protocols](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-protocols-sy0-701/) (5 min) and [Email Security](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/email-security-sy0-701/) (7 min). Lab: [Networking Concepts](https://tryhackme.com/room/networkingconcepts?pathCode=cybersecurity101).

- ☐ **Day 46.** Learn: [Firewalls](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/firewalls-sy0-701/) (12 min). Lab: [Networking Essentials](https://tryhackme.com/room/networkingessentials?pathCode=cybersecurity101).

- ☐ **Day 47.** Learn: [Firewall Types](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/firewall-types-sy0-701/) (8 min) and [Secure Communication](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/secure-communication-sy0-701/) (10 min). Lab: [Networking Core Protocols](https://tryhackme.com/room/networkingcoreprotocols?pathCode=cybersecurity101).

- ☐ **Day 48.** Learn: [DNS Attacks](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/dns-attacks-sy0-701/) (9 min) and [On-path Attacks](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/on-path-attacks-sy0-701/) (6 min). Lab: [Networking Secure Protocols](https://tryhackme.com/room/networkingsecureprotocols?pathCode=cybersecurity101).

- ☐ **Day 49.** Learn: [Security Tools](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-tools-sy0-701/) (14 min). Lab: [Wireshark: The Basics](https://tryhackme.com/room/wiresharkthebasics?pathCode=cybersecurity101).

- ☐ **Day 50, longer day.** Lab: [Tcpdump: The Basics](https://tryhackme.com/room/tcpdump?pathCode=cybersecurity101). Then write a short note in her repo: how a DNS lookup looks in Wireshark, with a screenshot of her own traffic.

- ☐ **Day 51, review.** Lab: [Nmap: The Basics](https://tryhackme.com/room/nmap?pathCode=cybersecurity101) (the only new room today). Then redo the Day 14 questions on networking (handbook questions 1 to 5) from memory.

## Week 8 (Days 52 to 60): Cryptography and the Phase 2 checkpoint

Focus: encryption, hashing and certificates, then a checkpoint. Password cracking (John the Ripper) is done only inside the TryHackMe room, on the practice hashes it gives her.

- ☐ **Day 52.** Learn: [Public Key Infrastructure](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/public-key-infrastructure-sy0-701/) (9 min). Lab: [Cryptography Basics](https://tryhackme.com/room/cryptographybasics?pathCode=cybersecurity101).

- ☐ **Day 53.** Learn: [Encrypting Data](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/encrypting-data-sy0-701/) (10 min). Lab: [Public Key Cryptography Basics](https://tryhackme.com/room/publickeycrypto?pathCode=cybersecurity101).

- ☐ **Day 54.** Learn: [Hashing and Digital Signatures](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/hashing-and-digital-signatures-sy0-701/) (10 min). Lab: [Hashing Basics](https://tryhackme.com/room/hashingbasics?pathCode=cybersecurity101).

- ☐ **Day 55.** Learn: [Certificates](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/certificates-sy0-701/) (15 min). Lab: [John the Ripper: The Basics](https://tryhackme.com/room/johntheripperbasics?pathCode=cybersecurity101).

- ☐ **Day 56.** Learn: [Cryptographic Attacks](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/cryptographic-attacks-sy0-701/) (10 min). Lab: [CyberChef: The Basics](https://tryhackme.com/room/cyberchefbasics), then practise encoding and decoding in [CyberChef](https://gchq.github.io/CyberChef/).

- ☐ **Day 57, longer day.** Write a one-page "Cryptography cheat sheet" in her repo: symmetric vs asymmetric, hashing vs encryption, what a certificate does. Then try OverTheWire [Natas Level 0](http://natas0.natas.labs.overthewire.org/) (username and password are both natas0; guide at [overthewire.org/wargames/natas](https://overthewire.org/wargames/natas/)).

- ☐ **Day 58, review.** No new material. Re-read her cheat sheets from Days 13, 36 and 57 and fix anything she now knows is wrong.

- ☐ **Day 59, project.** Capture her own traffic in Wireshark (one DNS lookup and one visit to a website). Write a one-page report in her repo: what each packet shows, with screenshots. Use only her own traffic.

- ☐ **Day 60, Phase 2 checkpoint.** Answer handbook questions 1 to 14 without searching. Target: 12 or more correct. For any she misses, reread the matching cheat sheet before starting Phase 3.

## Week 9 (Days 61 to 67): Web basics, Burp Suite and first web labs

Phase 3 begins. Focus: how web applications work, then her first hands-on web security labs. She does web labs only on TryHackMe and PortSwigger's own practice labs, which are built for this and are legal to test. She creates a free [PortSwigger account](https://portswigger.net/web-security) on Day 61.

- ☐ **Day 61.** Learn: [SQL Injection](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sql-injection-sy0-701/) (5 min) and [Cross-site Scripting](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/cross-site-scripting-sy0-701/) (9 min). Lab: [Web Application Basics](https://tryhackme.com/room/webapplicationbasics?pathCode=cybersecurity101).

- ☐ **Day 62.** Learn: [Application Attacks](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/application-attacks-sy0-701/) (12 min). Lab: [JavaScript Essentials](https://tryhackme.com/room/javascriptessentials?pathCode=cybersecurity101).

- ☐ **Day 63.** Learn: PortSwigger's [What is SQL injection](https://portswigger.net/web-security/sql-injection) page. Lab: [SQL Fundamentals](https://tryhackme.com/room/sqlfundamentals?pathCode=cybersecurity101).

- ☐ **Day 64.** [Download Burp Suite Community](https://portswigger.net/burp/communitydownload) and install it. Lab: [Burp Suite: The Basics](https://tryhackme.com/room/burpsuitebasics?pathCode=cybersecurity101).

- ☐ **Day 65.** PortSwigger lab: [SQL injection vulnerability in WHERE clause allowing retrieval of hidden data](https://portswigger.net/web-security/sql-injection/lab-retrieve-hidden-data). If the link does not open, find it in the [SQL injection learning path](https://portswigger.net/web-security/learning-paths/sql-injection) under "Retrieving hidden data".

- ☐ **Day 66, longer day.** PortSwigger lab: [SQL injection vulnerability allowing login bypass](https://portswigger.net/web-security/sql-injection/lab-login-bypass). Then write her first web security report in her repo using the handbook's format: description, evidence (a screenshot from the lab), impact, remediation (parameterised queries).

- ☐ **Day 67, review.** No new material. Redo the Day 65 lab without notes and explain out loud why a parameterised query stops SQL injection.

## Week 10 (Days 68 to 74): OWASP Top 10 and Natas

Focus: the most common web weaknesses, then hands-on practice in OverTheWire Natas. Each Natas level is its own website; the username is natas0, natas1 and so on, and each level's password is found in the level before. She never posts passwords in her write-ups.

- ☐ **Day 68.** Learn: [Application Security](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/application-security-sy0-701/) (8 min). Lab: [OWASP Top 10 2025: IAAA Failures](https://tryhackme.com/room/owasptopten2025one?pathCode=cybersecurity101).

- ☐ **Day 69.** Learn: the official [OWASP Top 10](https://owasp.org/www-project-top-ten/) page (skim the list). Lab: [OWASP Top 10 2025: Application Design Flaws](https://tryhackme.com/room/owasptopten2025two?pathCode=cybersecurity101).

- ☐ **Day 70.** Lab: [OWASP Top 10 2025: Insecure Data Handling](https://tryhackme.com/room/owasptopten2025three?pathCode=cybersecurity101). Note: write the Top 10 weaknesses in her own words, one line each.

- ☐ **Day 71.** Natas [Level 0](http://natas0.natas.labs.overthewire.org/), [1](http://natas1.natas.labs.overthewire.org/) and [2](http://natas2.natas.labs.overthewire.org/). Level rules and tips: [overthewire.org/wargames/natas](https://overthewire.org/wargames/natas/).

- ☐ **Day 72.** Natas [Level 3](http://natas3.natas.labs.overthewire.org/), [4](http://natas4.natas.labs.overthewire.org/) and [5](http://natas5.natas.labs.overthewire.org/).

- ☐ **Day 73, longer day.** Natas [Level 6](http://natas6.natas.labs.overthewire.org/) and [7](http://natas7.natas.labs.overthewire.org/). Then write a short note: what each level taught her about how websites trust the browser. No passwords.

- ☐ **Day 74, review.** No new material. Redo Natas Level 0 to 2 without notes and explain each weakness out loud.

## Week 11 (Days 75 to 81): SOC, logs, forensics and incident response

Focus: the defensive side. By the end she can read a log, explain what a SOC does and describe the steps of handling an incident.

- ☐ **Day 75.** Learn: [Security Monitoring](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/security-monitoring-sy0-701/) (10 min). Lab: [SOC Fundamentals](https://tryhackme.com/room/socfundamentals?pathCode=cybersecurity101).

- ☐ **Day 76.** Learn: [Incident Response](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-response-sy0-701/) (9 min) and [Incident Planning](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/incident-planning-sy0-701/) (7 min). Lab: [Digital Forensics Fundamentals](https://tryhackme.com/room/digitalforensicsfundamentals?pathCode=cybersecurity101).

- ☐ **Day 77.** Learn: [Digital Forensics](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/digital-forensics-sy0-701/) (10 min). Lab: [Incident Response Fundamentals](https://tryhackme.com/room/incidentresponsefundamentals?pathCode=cybersecurity101).

- ☐ **Day 78.** Learn: [Log Data](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/log-data-sy0-701/) (14 min). Lab: [Logs Fundamentals](https://tryhackme.com/room/logsfundamentals?pathCode=cybersecurity101).

- ☐ **Day 79.** Learn: [Monitoring Data](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/monitoring-data-sy0-701/) (7 min). Lab: [Introduction to SIEM](https://tryhackme.com/room/introtosiem?pathCode=cybersecurity101).

- ☐ **Day 80, longer day.** Lab: [Firewall Fundamentals](https://tryhackme.com/room/firewallfundamentals?pathCode=cybersecurity101). Project: extend her Day 43 Python script so it counts failed logins per IP address in a made-up log file and prints the top three. Then write a one-page mini incident report from that log: what happened, which IP, what she would do next.

- ☐ **Day 81, review.** No new material. Re-read her incident report and answer handbook questions 22 to 26 (SIEM, IOC, incident response) from memory.

## Week 12 (Days 82 to 90): Security tools, first CTFs and the final test

Focus: finish the security tools rooms, solve her first CTF challenges, tidy her portfolio and take the full test. picoCTF is free and now sits inside CMU's CyLab Security Academy; old picoCTF accounts still work, and if a link lands somewhere unexpected she starts from [picoctf.org](https://picoctf.org/). She never posts flags in her write-ups.

- ☐ **Day 82.** Learn: [Intrusion Prevention](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/intrusion-prevention-sy0-701/) (5 min). Lab: [IDS Fundamentals](https://tryhackme.com/room/idsfundamentals?pathCode=cybersecurity101).

- ☐ **Day 83.** Learn: [Vulnerability Scanning](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/vulnerability-scanning-sy0-701/) (8 min) and [Analyzing Vulnerabilities](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/analyzing-vulnerabilities-sy0-701/) (10 min). Lab: [Vulnerability Scanner Overview](https://tryhackme.com/room/vulnerabilityscanneroverview?pathCode=cybersecurity101).

- ☐ **Day 84.** Create a free [picoCTF](https://picoctf.org/) account. Solve 3 of the easiest General Skills challenges in the practice area.

- ☐ **Day 85.** picoCTF: solve 3 more challenges (try one Cryptography and one Web Exploitation).

- ☐ **Day 86, longer day.** picoCTF: solve 3 more. Then write up 2 of her 9 solved challenges in her repo: the problem, her steps and what she learned, with no flags.

- ☐ **Day 87.** Learn: [Penetration Testing](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/penetration-testing-sy0-701/) (6 min). Lab: [Security Principles](https://tryhackme.com/room/securityprinciples?pathCode=cybersecurity101).

- ☐ **Day 88.** Portfolio day. Tidy her GitHub repo: a README with who she is, what she has learned and links to every note and write-up. Check that no passwords, flags or personal data are in any file.

- ☐ **Day 89.** Take the handbook's full 30-question test with a 35-minute timer and no searching. Target: 24 or more.

- ☐ **Day 90, final check-in.** Complete the self-check below, then choose what to specialise in.

## Day 90 self-check and what comes next

She has a strong base when she can tick all of these honestly:

- ☐ I can explain end to end how a web page loads (DNS, TCP, HTTP, TLS) without notes.

- ☐ I can move around Linux, read file permissions and read a log file without hints.

- ☐ I can write a 30-line Python script, like my failed-login counter.

- ☐ I scored 24 or more out of 30 on the handbook test.

- ☐ My GitHub repo has at least 3 write-ups (the Wireshark report, a web security report and an incident report) plus my cheat sheets, and no flags or passwords.

- ☐ I know which area I enjoyed most: defensive work, web security or networking.

**Next:** from Day 91 she follows Track A (SOC analyst), Track B (web security and VAPT) or Track C (penetration testing), then builds her portfolio, practises, prepares for interviews and applies. The plan continues in the sections below.

Whichever she picks, she keeps writing up what she learns. Documented work counts more than certificates.

## After Day 90: the roadmap to Day 365

Days 91 to 180 are one track in depth, with daily links. Days 181 to 365 build the portfolio, CTF record, certification knowledge and applications, with weekly tasks and links. Dates below assume Day 1 is 1 December 2026; they shift if she starts later.

| Stage | Days | Approximate dates | Goal | What she has at the end |
| --- | --- | --- | --- | --- |
| Specialise | 91 to 180 | 1 Mar to 29 May 2027 | One track in depth | Track projects and 4 or more new write-ups |
| Portfolio v1 | 181 to 210 | 30 May to 28 Jun 2027 | A public, tidy portfolio | Repo structure, one-page resume, LinkedIn |
| CTFs and practice | 211 to 240 | 29 Jun to 28 Jul 2027 | A visible practice record | 30 or more challenges, 10 write-ups |
| Knowledge checks | 241 to 270 | 29 Jul to 27 Aug 2027 | Certification-level vocabulary | Security+ study done, practice-test scores |
| Second project | 271 to 300 | 28 Aug to 26 Sep 2027 | A larger project | Project 2 and 3, community involvement |
| Interview prep | 301 to 330 | 27 Sep to 26 Oct 2027 | Interview ready | Portfolio PDF, mock interviews |
| Application sprint | 331 to 365 | 27 Oct to 30 Nov 2027 | Applications sent | 15 targeted applications |

**How she picks a track on Day 91.** Look back at the Day 90 self-check. If she liked logs and incident reports (Week 11), choose **Track A, SOC analyst**. If she liked PortSwigger and Natas (Weeks 9 and 10), choose **Track B, web security and VAPT**. If she liked both offensive labs and wants networks and Active Directory too, choose **Track C, penetration testing**. She follows only one track, and can switch at Day 135 if it does not suit her.

**One rule for all offensive work:** she tests only systems she owns, local practice apps, or labs built for it (TryHackMe, PortSwigger, picoCTF, Hack The Box). Never any website, network or device without written permission.

## Day 91: choose a track and set up the portfolio repo

- ☐ **Choose the track.** Write 5 lines in her repo called "Why I chose this track": which Day 1 to 90 tasks she enjoyed most and which she did not. Then follow Track A, B or C below from Day 92.

- ☐ **Restructure the repo** into the structure below. Move her existing cheat sheets, the Wireshark report, the web report, the incident report and the picoCTF write-ups into the right folders, and add a short README.md to each folder.

- ☐ **Create a project README template** with these headings: project title, problem, objective, tools, setup, method, screenshots and evidence, findings, security impact, remediation, lessons learned. Every project from now on follows it.

```text
cybersecurity-portfolio/  README.md  01-network-security/   (README.md, screenshots/, reports/)  02-linux-security/     (README.md, notes/)  03-web-security/       (README.md, evidence/, reports/)  04-soc-lab/            (README.md, screenshots/, detections/)  CTF-writeups/          (picoCTF/, TryHackMe/, HackTheBox/)
```

## Track A: SOC analyst, part 1 (Days 92 to 104)

Focus: the TryHackMe [SOC Level 1 path](https://tryhackme.com/path/outline/soclevel1) (14 modules, 65 rooms, about 65 hours), done in order across Days 92 to 150. Rooms she already did earlier (like Introduction to SIEM, Wireshark: The Basics and IDS Fundamentals) she skips. Her notes and reports go in her repo's 04-soc-lab folder.

- ☐ **Day 92.** [Junior Security Analyst Intro](https://tryhackme.com/room/jrsecanalystintrouxo?pathCode=soclevel1) and [SOC Role in Blue Team](https://tryhackme.com/room/socroleinblueteam?pathCode=soclevel1).

- ☐ **Day 93.** [Humans as Attack Vectors](https://tryhackme.com/room/humansattackvectors?pathCode=soclevel1) and [Systems as Attack Vectors](https://tryhackme.com/room/systemsattackvectors?pathCode=soclevel1).

- ☐ **Day 94.** [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage?pathCode=soclevel1) and [SOC L1 Alert Reporting](https://tryhackme.com/room/socl1alertreporting?pathCode=soclevel1).

- ☐ **Day 95.** [SOC Workbooks and Lookups](https://tryhackme.com/room/socworkbookslookups?pathCode=soclevel1) and [SOC Metrics and Objectives](https://tryhackme.com/room/socmetricsobjectives?pathCode=soclevel1).

- ☐ **Day 96, longer day.** Write a one-page "How a SOC works" note in 04-soc-lab: the roles, how an alert is triaged and reported, and which metrics matter.

- ☐ **Day 97, review.** No new rooms. Explain the alert triage steps out loud and answer handbook questions 22 to 26 from memory.

- ☐ **Day 98.** [Introduction to EDR](https://tryhackme.com/room/introductiontoedrs?pathCode=soclevel1). (Introduction to SIEM was done on Day 79, so she skips it.)

- ☐ **Day 99.** [Splunk: The Basics](https://tryhackme.com/room/splunk101?pathCode=soclevel1).

- ☐ **Day 100.** [Elastic Stack: The Basics](https://tryhackme.com/room/investigatingwithelk101?pathCode=soclevel1).

- ☐ **Day 101.** [Introduction to SOAR](https://tryhackme.com/room/soar?pathCode=soclevel1).

- ☐ **Day 102.** [Pyramid Of Pain](https://tryhackme.com/room/pyramidofpainax?pathCode=soclevel1) and [Cyber Kill Chain](https://tryhackme.com/room/cyberkillchainzmt?pathCode=soclevel1).

- ☐ **Day 103, longer day.** Write a one-page "SOC tools" note: what EDR, SIEM and SOAR each do, with one example alert for each.

- ☐ **Day 104, review.** No new rooms. Redo one Splunk or Elastic search from memory and note what she forgot.

## Track A: SOC analyst, part 2 (Days 105 to 118)

Focus: attack frameworks, phishing analysis and network traffic analysis. Two portfolio pieces come out of this part: a phishing investigation report and a network traffic investigation.

- ☐ **Day 105.** [Unified Kill Chain](https://tryhackme.com/room/unifiedkillchain?pathCode=soclevel1) and [MITRE](https://tryhackme.com/room/mitre?pathCode=soclevel1).

- ☐ **Day 106.** [Summit](https://tryhackme.com/room/summit?pathCode=soclevel1).

- ☐ **Day 107.** [Eviction](https://tryhackme.com/room/eviction?pathCode=soclevel1).

- ☐ **Day 108.** [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe?pathCode=soclevel1) and [Phishing Emails in Action](https://tryhackme.com/room/phishingemails2rytmuv?pathCode=soclevel1).

- ☐ **Day 109.** [Phishing Analysis Tools](https://tryhackme.com/room/phishingemails3tryoe?pathCode=soclevel1) and [Phishing Prevention](https://tryhackme.com/room/phishingemails4gkxh?pathCode=soclevel1).

- ☐ **Day 110, longer day.** [The Greenholt Phish](https://tryhackme.com/room/phishingemails5fgjlzxc?pathCode=soclevel1) and [Snapped Phish-ing Line](https://tryhackme.com/room/snappedphishingline?pathCode=soclevel1). Then write a "Phishing email investigation report" in 04-soc-lab: the headers she checked, the suspicious indicators, her verdict and what she would do next.

- ☐ **Day 111, review.** No new rooms. Re-read her report and fix anything unclear. Answer handbook question 11 (phishing) in her own words.

- ☐ **Day 112.** [Network Traffic Basics](https://tryhackme.com/room/networktrafficbasics?pathCode=soclevel1).

- ☐ **Day 113.** [Wireshark: Packet Operations](https://tryhackme.com/room/wiresharkpacketoperations?pathCode=soclevel1). (Wireshark: The Basics was done on Day 49.)

- ☐ **Day 114.** [Wireshark: Traffic Analysis](https://tryhackme.com/room/wiresharktrafficanalysis?pathCode=soclevel1).

- ☐ **Day 115.** [NetworkMiner](https://tryhackme.com/room/networkminer?pathCode=soclevel1).

- ☐ **Day 116.** [Network Security Essentials](https://tryhackme.com/room/networksecurityessentials?pathCode=soclevel1).

- ☐ **Day 117, longer day.** Write a "Network traffic investigation" in 01-network-security using the sample capture from the Wireshark Traffic Analysis room: what was normal, what was suspicious, the evidence, her conclusion.

- ☐ **Day 118, review.** No new rooms. Redo a Wireshark filter exercise without hints.

## Track A: SOC analyst, part 3 (Days 119 to 132)

Focus: detecting attacks in network, web, Windows and Linux logs.

- ☐ **Day 119.** [Network Discovery Detection](https://tryhackme.com/room/networkdiscoverydetection?pathCode=soclevel1).

- ☐ **Day 120.** [Data Exfiltration Detection](https://tryhackme.com/room/dataexfildetection?pathCode=soclevel1) and [Man-in-the-Middle Detection](https://tryhackme.com/room/mitmdetection?pathCode=soclevel1).

- ☐ **Day 121.** [Snort](https://tryhackme.com/room/snort?pathCode=soclevel1). (IDS Fundamentals was done on Day 82.)

- ☐ **Day 122.** [Web Security Essentials](https://tryhackme.com/room/websecurityessentials?pathCode=soclevel1) and [Detecting Web Attacks](https://tryhackme.com/room/detectingwebattacks?pathCode=soclevel1).

- ☐ **Day 123.** [Detecting Web Shells](https://tryhackme.com/room/detectingwebshells?pathCode=soclevel1) and [Detecting Web DDoS](https://tryhackme.com/room/detectingwebddos?pathCode=soclevel1).

- ☐ **Day 124, longer day.** Write a "Detecting web attacks from logs" note in 04-soc-lab: what a SQL injection, a web shell and a DDoS look like in a web server log.

- ☐ **Day 125, review.** No new rooms. Explain the three web attacks and how each shows up in logs, out loud, without notes.

- ☐ **Day 126.** [Windows Logging for SOC](https://tryhackme.com/room/windowsloggingforsoc?pathCode=soclevel1).

- ☐ **Day 127.** [Windows Threat Detection 1](https://tryhackme.com/room/windowsthreatdetection1?pathCode=soclevel1).

- ☐ **Day 128.** [Windows Threat Detection 2](https://tryhackme.com/room/windowsthreatdetection2?pathCode=soclevel1).

- ☐ **Day 129.** [Windows Threat Detection 3](https://tryhackme.com/room/windowsthreatdetection3?pathCode=soclevel1) and [Linux Logging for SOC](https://tryhackme.com/room/linuxloggingforsoc?pathCode=soclevel1).

- ☐ **Day 130.** [Linux Threat Detection 1](https://tryhackme.com/room/linuxthreatdetection1?pathCode=soclevel1) and [Linux Threat Detection 2](https://tryhackme.com/room/linuxthreatdetection2?pathCode=soclevel1).

- ☐ **Day 131, longer day.** [Linux Threat Detection 3](https://tryhackme.com/room/linuxthreatdetection3?pathCode=soclevel1). Then write a "Windows vs Linux logs" cheat sheet: where each keeps logs, the key event types and what suspicious activity looks like.

- ☐ **Day 132, review.** No new rooms. Use her cheat sheet to answer: "A user reports 15 failed logins then a success. Which logs do I check on Windows and on Linux?"

## Track A: SOC analyst, part 4 (Days 133 to 146)

Focus: malware concepts, threat intelligence and hands-on SIEM alert triage. This part produces her SIEM alert triage report.

- ☐ **Day 133.** [Malware Classification](https://tryhackme.com/room/malwareclassification?pathCode=soclevel1) and [Intro to Malware Analysis](https://tryhackme.com/room/intromalwareanalysis?pathCode=soclevel1).

- ☐ **Day 134.** [Living Off the Land Attacks](https://tryhackme.com/room/livingoffthelandattacks?pathCode=soclevel1) and [Shadow Trace](https://tryhackme.com/room/shadowtrace?pathCode=soclevel1).

- ☐ **Day 135.** [Intro to Cyber Threat Intel](https://tryhackme.com/room/cyberthreatintel?pathCode=soclevel1) and [File and Hash Threat Intel](https://tryhackme.com/room/fileandhashthreatintel?pathCode=soclevel1).

- ☐ **Day 136.** [IP and Domain Threat Intel](https://tryhackme.com/room/ipanddomainthreatintel?pathCode=soclevel1).

- ☐ **Day 137.** [Invite Only](https://tryhackme.com/room/invite-only?pathCode=soclevel1).

- ☐ **Day 138, longer day.** Write a "Threat intel lookup" note in 04-soc-lab: how she checks a suspicious file hash, IP and domain, using only the tools taught in the rooms.

- ☐ **Day 139, review and track check.** No new rooms. Ask herself honestly: do I still want SOC? If not, this is the last easy point to switch to Track B or C (her notes carry over).

- ☐ **Day 140.** [Log Analysis with SIEM](https://tryhackme.com/room/loganalysiswithsiem?pathCode=soclevel1).

- ☐ **Day 141.** [Alert Triage With Splunk](https://tryhackme.com/room/alerttriagewithsplunk?pathCode=soclevel1).

- ☐ **Day 142.** [Alert Triage With Elastic](https://tryhackme.com/room/alerttriagewithelastic?pathCode=soclevel1).

- ☐ **Day 143.** [ItsyBitsy](https://tryhackme.com/room/itsybitsy?pathCode=soclevel1).

- ☐ **Day 144.** [Benign](https://tryhackme.com/room/benign?pathCode=soclevel1).

- ☐ **Day 145, longer day.** Write a "SIEM alert triage report" in 04-soc-lab from ItsyBitsy or Benign: the alert, what she checked, severity, impact, and recommended action. No flags.

- ☐ **Day 146, review.** No new rooms. Re-read the report and check it against the handbook's SOC test: identify what happened, examine logs, find indicators, set severity, explain impact, recommend containment.

## Track A: SOC analyst, part 5 (Days 147 to 160)

Focus: the path's capstone challenges, then her own Wazuh mini SOC lab. Wazuh is free and open source. Before installing, she checks the hardware table and supported systems (Ubuntu 22.04 and 24.04 are listed) in the [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html). If her laptop cannot run two virtual machines, she skips the lab and does extra rooms from the [SOC Level 1 path](https://tryhackme.com/path/outline/soclevel1) instead. She generates test events only on machines she owns.

- ☐ **Day 147.** [Tempest](https://tryhackme.com/room/tempestincident?pathCode=soclevel1).

- ☐ **Day 148.** [Boogeyman 1](https://tryhackme.com/room/boogeyman1?pathCode=soclevel1).

- ☐ **Day 149.** [Boogeyman 2](https://tryhackme.com/room/boogeyman2?pathCode=soclevel1).

- ☐ **Day 150.** [Boogeyman 3](https://tryhackme.com/room/boogeyman3?pathCode=soclevel1).

- ☐ **Day 151, longer day.** Pick her favourite capstone and write a full incident report for it in 04-soc-lab (what happened, timeline, indicators, impact, recommended actions). No flags.

- ☐ **Day 152.** Read the [Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html). Install [VirtualBox](https://www.virtualbox.org/) and create an Ubuntu virtual machine (22.04 or 24.04) for the Wazuh server.

- ☐ **Day 153, review.** No new material. Re-read the incident report from Day 151 and fix gaps.

- ☐ **Day 154.** Install Wazuh on the Ubuntu VM with the installation assistant from the quickstart. Keep the generated passwords in a password manager or private file, never in her GitHub repo.

- ☐ **Day 155.** Log in to the Wazuh dashboard and explore it: the agents, security events and dashboards pages. Screenshot each.

- ☐ **Day 156.** Install a Wazuh agent on a second machine she owns (a second VM or her own computer) by following the instructions inside the Wazuh dashboard.

- ☐ **Day 157.** On her own VM, create a few failed logins on purpose. Find them in the Wazuh dashboard and note which rule fired.

- ☐ **Day 158, longer day.** Write the project README "Wazuh mini SOC lab" in 04-soc-lab using the project template from Day 91, with screenshots and the alerts she found.

- ☐ **Day 159.** Add a detections folder with three short notes: one alert she triaged, why it fired and what she would do next.

- ☐ **Day 160, review.** No new material. Re-read the README as if she were a recruiter and fix gaps.

## Track A: SOC analyst, part 6 (Days 161 to 180)

Focus: more blue team practice, the handbook's mock SOC assessment and the Day 180 checkpoint. LetsDefend merged into Hack The Box in 2026; its courses now live on HTB Academy and Labs ([details](https://www.hackthebox.com/letsdefend-to-hackthebox)). Some content is free, some is paid, so she uses only the free parts. CyberDefenders challenge availability can also change.

- ☐ **Day 161.** Create a free [CyberDefenders](https://cyberdefenders.org/) account and solve the easiest free challenge she can find.

- ☐ **Day 162.** CyberDefenders: a second easy free challenge.

- ☐ **Day 163.** CyberDefenders: a third free challenge, preferably a phishing or network one.

- ☐ **Day 164.** Try one free challenge on [Blue Team Labs Online](https://blueteamlabs.online/).

- ☐ **Day 165, longer day.** Write up two of the challenges in CTF-writeups: the scenario, her steps, what she learned. No answers or flags.

- ☐ **Day 166.** Free Hack The Box content: look for the free SOC Fundamentals and Phishing Email Analysis beginner courses on [HTB Academy](https://academy.hackthebox.com/) (skip anything paid).

- ☐ **Day 167, review.** No new material. Redo one challenge without notes.

- ☐ **Day 168.** Mock assessment, part 1: make a sample authentication log (a text file she writes herself or generates with her Python script) with 15 failed logins from one unfamiliar IP address, followed by one success.

- ☐ **Day 169.** Examine the log: find the suspicious IP address and the affected account.

- ☐ **Day 170.** Build the event timeline: when it started, how fast, when it ended.

- ☐ **Day 171.** Check whether a successful login followed, and judge the impact.

- ☐ **Day 172.** Decide containment and monitoring actions: what to block, what to reset, what to watch.

- ☐ **Day 173, longer day.** Write the two-page incident investigation report with evidence and recommendations. Add it to 04-soc-lab.

- ☐ **Day 174, review.** No new material. Re-read the report and fix gaps.

- ☐ **Day 175.** Check every 04-soc-lab file for passwords, flags and personal data. Remove anything private.

- ☐ **Day 176.** Update the main README: add a SOC section listing the Wazuh lab, the phishing report, the network traffic investigation, the SIEM triage report and the mock assessment.

- ☐ **Day 177.** Explain each SOC project out loud for 2 minutes without notes.

- ☐ **Day 178.** Take the handbook's 30-question test again, timed to 35 minutes. Target: 26 or more.

- ☐ **Day 179.** Revise the weakest topics from Day 178.

- ☐ **Day 180, checkpoint.** She ticks: SOC Level 1 path mostly done, Wazuh lab documented, 3 reports in her repo, 10 or more notes in 04-soc-lab, test score 26 or more. Then go to Days 181 to 210.

## Track B: Web security and VAPT, part 1 (Days 92 to 104)

Focus: how a web penetration test is structured, then PortSwigger labs. The rooms come from the TryHackMe [Jr Penetration Tester path](https://tryhackme.com/path/outline/jrpenetrationtester). She keeps a lab counter in 03-web-security (Apprentice labs done, Practitioner labs done). The handbook's target before applying for web security or VAPT internships is 20 Apprentice and 5 Practitioner labs. PortSwigger labs are built for practice; she never tests real websites.

- ☐ **Day 92.** [Guided Pentest: Web](https://tryhackme.com/room/guidedpentestweb?pathCode=jrpenetrationtester).

- ☐ **Day 93.** [Dive Into Pentesting](https://tryhackme.com/room/diveintopentesting?pathCode=jrpenetrationtester) and [Penetration Testing Frameworks](https://tryhackme.com/room/penetrationtestingframeworks?pathCode=jrpenetrationtester).

- ☐ **Day 94.** [Walking An Application](https://tryhackme.com/room/walkinganapp?pathCode=jrpenetrationtester).

- ☐ **Day 95.** [Content Discovery](https://tryhackme.com/room/contentdiscoveryx?pathCode=jrpenetrationtester) and [Modern Web Stacks](https://tryhackme.com/room/modernwebstacks?pathCode=jrpenetrationtester).

- ☐ **Day 96, longer day.** Write a one-page note in 03-web-security: "How a web pentest is structured" (scope, recon, testing, reporting).

- ☐ **Day 97, review.** No new rooms. Redo the Day 65 SQL injection lab without notes.

- ☐ **Day 98.** [Web Server Attacks - I](https://tryhackme.com/room/webserverattacks?pathCode=jrpenetrationtester).

- ☐ **Day 99.** [Web Server Attacks - II](https://tryhackme.com/room/webserverattacks2?pathCode=jrpenetrationtester).

- ☐ **Day 100.** Read the PortSwigger [Authentication](https://portswigger.net/web-security/authentication) page and solve 3 Apprentice labs listed at the bottom.

- ☐ **Day 101.** Authentication: solve 2 more Apprentice labs and update her lab counter.

- ☐ **Day 102.** Read the [Access control vulnerabilities](https://portswigger.net/web-security/access-control) page and solve 3 Apprentice labs.

- ☐ **Day 103, longer day.** Write a "Broken access control" report in 03-web-security using the handbook's format: description, evidence from a lab, impact, remediation.

- ☐ **Day 104, review.** No new material. Explain broken authentication and broken access control out loud in 1 minute each.

## Track B: Web security and VAPT, part 2 (Days 105 to 118)

Focus: Burp Suite (which she installed on Day 64), XSS and the common web vulnerabilities.

- ☐ **Day 105.** [Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater?pathCode=jrpenetrationtester).

- ☐ **Day 106.** [Burp Suite: Intruder](https://tryhackme.com/room/burpsuiteintruder?pathCode=jrpenetrationtester).

- ☐ **Day 107.** [Burp Suite: Other Modules](https://tryhackme.com/room/burpsuiteom?pathCode=jrpenetrationtester).

- ☐ **Day 108.** [Burp Suite: Extensions](https://tryhackme.com/room/burpsuiteextensions?pathCode=jrpenetrationtester).

- ☐ **Day 109.** [XSS Introduction](https://tryhackme.com/room/xssintroduction?pathCode=jrpenetrationtester). Then read PortSwigger's [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) page and solve 3 Apprentice labs.

- ☐ **Day 110, longer day.** Write an "XSS" report in 03-web-security: what it is, evidence from a lab, impact, and the fixes (output encoding, safe templating, a Content Security Policy).

- ☐ **Day 111, review.** No new material. Update her lab counter and redo one XSS lab without notes.

- ☐ **Day 112.** [SQL Injection Introduction](https://tryhackme.com/room/sqlinjectionintroduction?pathCode=jrpenetrationtester).

- ☐ **Day 113.** [CSRF Introduction](https://tryhackme.com/room/csrfintroduction?pathCode=jrpenetrationtester).

- ☐ **Day 114.** [Intro to SSRF](https://tryhackme.com/room/ssrfqi?pathCode=jrpenetrationtester).

- ☐ **Day 115.** [IDOR](https://tryhackme.com/room/idor?pathCode=jrpenetrationtester).

- ☐ **Day 116.** [Recruit](https://tryhackme.com/room/recruitwebchallenge?pathCode=jrpenetrationtester) (a challenge, so she tries it without hints first).

- ☐ **Day 117, longer day.** Write an "IDOR" report in 03-web-security using the handbook's format.

- ☐ **Day 118, review.** No new rooms. Answer handbook questions 15 to 19 (web security) from memory.

## Track B: Web security and VAPT, part 3 (Days 119 to 132)

Focus: more web vulnerabilities, then her first five PortSwigger Practitioner labs. The Practitioner labs below are all in PortSwigger's [SQL injection learning path](https://portswigger.net/web-security/learning-paths/sql-injection); she finds each by its exact title.

- ☐ **Day 119.** [Session Management](https://tryhackme.com/room/sessionmanagement?pathCode=jrpenetrationtester).

- ☐ **Day 120.** [Broken Authentication](https://tryhackme.com/room/brokenauthentication?pathCode=jrpenetrationtester).

- ☐ **Day 121.** [File Inclusion](https://tryhackme.com/room/fileinc?pathCode=jrpenetrationtester).

- ☐ **Day 122.** [Command Injection](https://tryhackme.com/room/oscommandinjection?pathCode=jrpenetrationtester).

- ☐ **Day 123.** [API Pentesting](https://tryhackme.com/room/apitesting?pathCode=jrpenetrationtester).

- ☐ **Day 124, longer day.** [Support](https://tryhackme.com/room/support?pathCode=jrpenetrationtester) (a challenge, so she tries it without hints first). Then write a short note in 03-web-security on which vulnerability she found hardest and why.

- ☐ **Day 125, review.** No new rooms. Redo one earlier lab without notes.

- ☐ **Day 126.** Practitioner lab: "SQL injection UNION attack, determining the number of columns returned by the query".

- ☐ **Day 127.** Practitioner lab: "SQL injection UNION attack, finding a column containing text".

- ☐ **Day 128.** Practitioner lab: "SQL injection UNION attack, retrieving data from other tables".

- ☐ **Day 129.** Practitioner lab: "SQL injection UNION attack, retrieving multiple values in a single column".

- ☐ **Day 130.** Practitioner lab: "Blind SQL injection with conditional responses".

- ☐ **Day 131, longer day.** Write up one Practitioner lab in 03-web-security: the problem, her steps, the impact and the fix. Update her lab counter.

- ☐ **Day 132, review.** No new material. Explain the difference between UNION-based and blind SQL injection in 2 minutes.

## Track B: Web security and VAPT, part 4 (Days 133 to 146)

Focus: her first full web application assessment of [OWASP Juice Shop](https://owasp-juice.shop) (an intentionally vulnerable app), running only on her own computer, plus professional reporting. By Day 135 she can switch tracks if this one does not suit her (see Day 91).

- ☐ **Day 133.** Install Juice Shop from its [GitHub page](https://github.com/juice-shop/juice-shop). The simplest route is Docker: docker run --rm -p 127.0.0.1:3000:3000 bkimminich/juice-shop, then open http://localhost:3000. The 127.0.0.1 part keeps it reachable only from her own computer.

- ☐ **Day 134.** Read the first chapters of the free companion guide, [Pwning OWASP Juice Shop](https://pwning.owasp-juice.shop), and find the score board.

- ☐ **Day 135.** Juice Shop: solve 3 injection challenges.

- ☐ **Day 136.** Juice Shop: solve 3 broken access control challenges.

- ☐ **Day 137.** Juice Shop: solve 3 XSS challenges.

- ☐ **Day 138, longer day.** Start the assessment report in 03-web-security: a findings table with title, where she found it, severity, and short evidence for each issue.

- ☐ **Day 139, review.** No new material. Check every finding is reproducible from her notes.

- ☐ **Day 140.** [Planning and Scoping](https://tryhackme.com/room/planningandscoping?pathCode=jrpenetrationtester).

- ☐ **Day 141.** [Writing Pentest Reports](https://tryhackme.com/room/writingpentestreports?pathCode=jrpenetrationtester).

- ☐ **Day 142.** [Threat Modeling for Pentesters](https://tryhackme.com/room/threatmodelingforpentesters?pathCode=jrpenetrationtester).

- ☐ **Day 143.** [Re-Testing](https://tryhackme.com/room/retesting?pathCode=jrpenetrationtester).

- ☐ **Day 144.** For each Juice Shop finding, add a severity based on the real tested impact, plus remediation steps. She never exaggerates severity.

- ☐ **Day 145, longer day.** Finish the full report: scope, method, findings (description, evidence, impact, reproduction steps, remediation, references to OWASP) and conclusion.

- ☐ **Day 146, review.** No new material. Re-read the report as if she were the client and fix unclear parts.

## Track B: Web security and VAPT, part 5 (Days 147 to 160)

Focus: Python for security work, ending in a small tool she builds herself: a security-header checker. She runs it only against her own local Juice Shop.

- ☐ **Day 147.** [Python: Core Concepts](https://tryhackme.com/room/pythoncoreconcepts?pathCode=jrpenetrationtester).

- ☐ **Day 148.** [Python: Building Scripts](https://tryhackme.com/room/pythonbuildingscripts?pathCode=jrpenetrationtester).

- ☐ **Day 149.** [Automate the Boring Stuff, Chapter 6: Lists](https://automatetheboringstuff.com/3e/chapter6.html).

- ☐ **Day 150.** [Chapter 7: Dictionaries and Structuring Data](https://automatetheboringstuff.com/3e/chapter7.html).

- ☐ **Day 151, longer day.** [Chapter 10: Reading and Writing Files](https://automatetheboringstuff.com/3e/chapter10.html). Then rewrite her Day 43 log script so it takes a file name as input.

- ☐ **Day 152.** [Chapter 13: Web Scraping](https://automatetheboringstuff.com/3e/chapter13.html), to see how Python fetches a web page.

- ☐ **Day 153, review.** No new material. Re-run her scripts and fix any bugs.

- ☐ **Day 154.** Project design: write down which security headers a safe site should send (such as Content-Security-Policy and X-Frame-Options) and what each protects against, using PortSwigger and OWASP pages.

- ☐ **Day 155.** Build the script: it fetches http://localhost:3000, lists which headers are present and which are missing.

- ☐ **Day 156.** Test it against her local Juice Shop and fix bugs.

- ☐ **Day 157.** Add a plain-text report file as output.

- ☐ **Day 158, longer day.** Write the project README with screenshots, using the Day 91 template.

- ☐ **Day 159.** Push the project to a new folder in her repo and check it contains no secrets.

- ☐ **Day 160, review.** No new material. Explain how the script works out loud for 2 minutes.

## Track B: Web security and VAPT, part 6 (Days 161 to 180)

Focus: more PortSwigger topics, API security, the handbook's mock VAPT assessment and the Day 180 checkpoint.

- ☐ **Day 161.** Read the [Path traversal](https://portswigger.net/web-security/file-path-traversal) page and solve 3 Apprentice labs.

- ☐ **Day 162.** Read the [OS command injection](https://portswigger.net/web-security/os-command-injection) page and solve 2 Apprentice labs.

- ☐ **Day 163.** Read the [SSRF](https://portswigger.net/web-security/ssrf) page and solve 2 Apprentice labs.

- ☐ **Day 164.** Read the [CSRF](https://portswigger.net/web-security/csrf) page and solve 2 Apprentice labs.

- ☐ **Day 165, longer day.** Write up two of today's labs in 03-web-security.

- ☐ **Day 166.** Check her lab counter: she needs at least 20 Apprentice and 5 Practitioner labs. If she is short, do the extra labs from the [all labs list](https://portswigger.net/web-security/all-labs).

- ☐ **Day 167, review.** No new material. Redo one lab without notes.

- ☐ **Day 168.** Read PortSwigger's [API testing](https://portswigger.net/web-security/api-testing) page.

- ☐ **Day 169.** Start the free course at [APIsec University](https://www.apisecuniversity.com/).

- ☐ **Day 170.** Test her local Juice Shop's REST API for two issues she can document.

- ☐ **Day 171.** Write the "API security assessment" in 03-web-security: the two issues, evidence, impact and fixes.

- ☐ **Day 172, longer day.** Mock assessment, part 1 (handbook assignment 2): write down the scope and list the application's entry points.

- ☐ **Day 173.** Mock assessment: examine authentication and access controls.

- ☐ **Day 174.** Mock assessment: test chosen OWASP vulnerabilities and record reproducible evidence.

- ☐ **Day 175.** Mock assessment: set severity from the tested impact and write the remediation.

- ☐ **Day 176.** Mock assessment: write the full vulnerability assessment report and export it as a PDF.

- ☐ **Day 177.** Explain each web project out loud for 2 minutes without notes.

- ☐ **Day 178.** Take the handbook's 30-question test again, timed to 35 minutes. Target: 26 or more.

- ☐ **Day 179.** Update the main README with a web security section listing every report, the header checker and the Juice Shop assessment. Check for secrets.

- ☐ **Day 180, checkpoint.** She ticks: 20 or more Apprentice and 5 or more Practitioner labs, a Juice Shop assessment report, an API assessment, the header checker, test score 26 or more. Then go to Days 181 to 210.

## Track C: Penetration testing, part 1 (Days 92 to 104)

Focus: the TryHackMe [Jr Penetration Tester path](https://tryhackme.com/path/outline/jrpenetrationtester) (18 modules, 98 rooms, about 95 hours), done in order across Days 92 to 179. Rooms she already did (Offensive Security Intro, Defensive Security Intro, Search Skills, Burp Suite: The Basics, the OWASP Top 10 rooms, Python: Simple Demo) she skips. She notes each room in a 05-pentest folder she adds to her repo. All attacks happen only inside the TryHackMe machines; never on any real system she does not own.

- ☐ **Day 92.** [Guided Pentest: Web](https://tryhackme.com/room/guidedpentestweb?pathCode=jrpenetrationtester).

- ☐ **Day 93.** [Guided Pentest: Infrastructure](https://tryhackme.com/room/guidedpentestinfrastructure?pathCode=jrpenetrationtester).

- ☐ **Day 94.** [Dive Into Pentesting](https://tryhackme.com/room/diveintopentesting?pathCode=jrpenetrationtester).

- ☐ **Day 95.** [Cyber Kill Chain](https://tryhackme.com/room/cyberkillchain?pathCode=jrpenetrationtester) and [Penetration Testing Frameworks](https://tryhackme.com/room/penetrationtestingframeworks?pathCode=jrpenetrationtester).

- ☐ **Day 96, longer day.** Write a one-page note in 05-pentest: "How a penetration test is structured" (scope, recon, scanning, exploitation, reporting).

- ☐ **Day 97, review.** No new rooms. Explain the kill chain steps out loud.

- ☐ **Day 98.** [Passive Reconnaissance](https://tryhackme.com/room/passiverecon?pathCode=jrpenetrationtester).

- ☐ **Day 99.** [Active Reconnaissance](https://tryhackme.com/room/activerecon?pathCode=jrpenetrationtester).

- ☐ **Day 100.** [Protocols and Servers](https://tryhackme.com/room/protocolsandservers?pathCode=jrpenetrationtester).

- ☐ **Day 101.** [Protocols and Servers 2](https://tryhackme.com/room/protocolsandservers2?pathCode=jrpenetrationtester).

- ☐ **Day 102.** [Nmap Live Host Discovery](https://tryhackme.com/room/nmap01?pathCode=jrpenetrationtester).

- ☐ **Day 103, longer day.** Write a "Reconnaissance methodology" note in 05-pentest: passive vs active recon, what each reveals.

- ☐ **Day 104, review.** No new rooms. Answer handbook question 20 (Nmap) in her own words.

## Track C: Penetration testing, part 2 (Days 105 to 118)

Focus: the rest of Nmap, web application basics and Burp Suite.

- ☐ **Day 105.** [Nmap Basic Port Scans](https://tryhackme.com/room/nmap02?pathCode=jrpenetrationtester).

- ☐ **Day 106.** [Nmap Advanced Port Scans](https://tryhackme.com/room/nmap03?pathCode=jrpenetrationtester).

- ☐ **Day 107.** [Nmap Post Port Scans](https://tryhackme.com/room/nmap04?pathCode=jrpenetrationtester).

- ☐ **Day 108.** [Walking An Application](https://tryhackme.com/room/walkinganapp?pathCode=jrpenetrationtester).

- ☐ **Day 109.** [Content Discovery](https://tryhackme.com/room/contentdiscoveryx?pathCode=jrpenetrationtester).

- ☐ **Day 110, longer day.** [Modern Web Stacks](https://tryhackme.com/room/modernwebstacks?pathCode=jrpenetrationtester). Then write an "Nmap cheat sheet" in 05-pentest: the scan types she used and when to use each.

- ☐ **Day 111, review.** No new rooms. Redo one Nmap scan from a room without hints.

- ☐ **Day 112.** [Web Server Attacks - I](https://tryhackme.com/room/webserverattacks?pathCode=jrpenetrationtester).

- ☐ **Day 113.** [Web Server Attacks - II](https://tryhackme.com/room/webserverattacks2?pathCode=jrpenetrationtester).

- ☐ **Day 114.** [Burp Suite: Repeater](https://tryhackme.com/room/burpsuiterepeater?pathCode=jrpenetrationtester).

- ☐ **Day 115.** [Burp Suite: Intruder](https://tryhackme.com/room/burpsuiteintruder?pathCode=jrpenetrationtester).

- ☐ **Day 116.** [Burp Suite: Other Modules](https://tryhackme.com/room/burpsuiteom?pathCode=jrpenetrationtester) and [Burp Suite: Extensions](https://tryhackme.com/room/burpsuiteextensions?pathCode=jrpenetrationtester).

- ☐ **Day 117, longer day.** Write a "Burp Suite workflow" note in 05-pentest: how she uses the proxy, repeater and intruder on a lab.

- ☐ **Day 118, review.** No new rooms. Explain what each Burp tool is for.

## Track C: Penetration testing, part 3 (Days 119 to 132)

Focus: common web vulnerabilities, in the TryHackMe lab machines.

- ☐ **Day 119.** [SQL Injection Introduction](https://tryhackme.com/room/sqlinjectionintroduction?pathCode=jrpenetrationtester).

- ☐ **Day 120.** [CSRF Introduction](https://tryhackme.com/room/csrfintroduction?pathCode=jrpenetrationtester) and [XSS Introduction](https://tryhackme.com/room/xssintroduction?pathCode=jrpenetrationtester).

- ☐ **Day 121.** [Intro to SSRF](https://tryhackme.com/room/ssrfqi?pathCode=jrpenetrationtester).

- ☐ **Day 122.** [IDOR](https://tryhackme.com/room/idor?pathCode=jrpenetrationtester).

- ☐ **Day 123.** [Recruit](https://tryhackme.com/room/recruitwebchallenge?pathCode=jrpenetrationtester) (a challenge, so she tries it without hints first).

- ☐ **Day 124, longer day.** Write a short web vulnerability report in 05-pentest using the handbook's format (description, evidence, impact, remediation) for one issue from this week.

- ☐ **Day 125, review.** No new rooms. Answer handbook questions 15 to 19 from memory.

- ☐ **Day 126.** [Session Management](https://tryhackme.com/room/sessionmanagement?pathCode=jrpenetrationtester).

- ☐ **Day 127.** [Broken Authentication](https://tryhackme.com/room/brokenauthentication?pathCode=jrpenetrationtester).

- ☐ **Day 128.** [File Inclusion](https://tryhackme.com/room/fileinc?pathCode=jrpenetrationtester).

- ☐ **Day 129.** [Command Injection](https://tryhackme.com/room/oscommandinjection?pathCode=jrpenetrationtester).

- ☐ **Day 130.** [API Pentesting](https://tryhackme.com/room/apitesting?pathCode=jrpenetrationtester).

- ☐ **Day 131, longer day.** [Support](https://tryhackme.com/room/support?pathCode=jrpenetrationtester) (a challenge). Then write a one-page note listing the web vulnerabilities she has met and one fix for each.

- ☐ **Day 132, review.** No new rooms. Redo one earlier lab without notes.

## Track C: Penetration testing, part 4 (Days 133 to 146)

Focus: researching vulnerabilities, password attacks and Metasploit, all inside lab machines. By Day 135 she can switch tracks if this one does not suit her (see Day 91). The two CVE rooms on Day 137 are advanced; if they are too hard, she skips them and moves on.

- ☐ **Day 133.** [Understanding Vulnerability Databases](https://tryhackme.com/room/understandingvulnerabilitydatabases?pathCode=jrpenetrationtester).

- ☐ **Day 134.** [Vulnerability Scanning Tools](https://tryhackme.com/room/vulnerabilityscanningtools?pathCode=jrpenetrationtester).

- ☐ **Day 135.** [Basic Vulnerability Identification Techniques](https://tryhackme.com/room/basicvulnerabilityidentificationtechniques?pathCode=jrpenetrationtester).

- ☐ **Day 136.** [NoScope: Finding RCE](https://tryhackme.com/room/noscoperce?pathCode=jrpenetrationtester).

- ☐ **Day 137.** Optional advanced rooms: [n8n: CVE-2025-68613](https://tryhackme.com/room/n8ncve202568613?pathCode=jrpenetrationtester) and [AD: BadSuccessor](https://tryhackme.com/room/adbadsuccessor?pathCode=jrpenetrationtester).

- ☐ **Day 138, longer day.** Write a note in 05-pentest: "How I research a vulnerability" (find the CVE, understand the cause, check the fix).

- ☐ **Day 139, review.** No new rooms. Explain what a CVE is and how severity is scored.

- ☐ **Day 140.** [Phishing Basics](https://tryhackme.com/room/phishingbasics?pathCode=jrpenetrationtester) and [Introduction to Wordlists](https://tryhackme.com/room/introductiontowordlists?pathCode=jrpenetrationtester).

- ☐ **Day 141.** [Hydra](https://tryhackme.com/room/hydra?pathCode=jrpenetrationtester).

- ☐ **Day 142.** [Password Cracking](https://tryhackme.com/room/passwordcracking?pathCode=jrpenetrationtester).

- ☐ **Day 143.** [Checkmate](https://tryhackme.com/room/checkmate?pathCode=jrpenetrationtester) (a challenge).

- ☐ **Day 144.** [Metasploit: The Basics](https://tryhackme.com/room/metasploitthebasics?pathCode=jrpenetrationtester).

- ☐ **Day 145, longer day.** [Metasploit: Scanning and Exploitation](https://tryhackme.com/room/metasploitscanningandexploitation?pathCode=jrpenetrationtester). Then write a note on strong passwords and why the attacks in this part work.

- ☐ **Day 146, review.** No new rooms. Explain the difference between a scan, an exploit and a payload.

## Track C: Penetration testing, part 5 (Days 147 to 160)

Focus: the rest of Metasploit, shells and privilege escalation, all inside lab machines.

- ☐ **Day 147.** [Metasploit: Post-Exploitation](https://tryhackme.com/room/metasploitpostexploitation?pathCode=jrpenetrationtester).

- ☐ **Day 148.** [Metasploit: Payload Generation](https://tryhackme.com/room/metasploitpayloadgeneration?pathCode=jrpenetrationtester).

- ☐ **Day 149.** [Exploitation and Weaponisation](https://tryhackme.com/room/exploitationandweaponisation?pathCode=jrpenetrationtester).

- ☐ **Day 150.** [Shells & Listeners Fundamentals](https://tryhackme.com/room/shellsfundamentals?pathCode=jrpenetrationtester).

- ☐ **Day 151, longer day.** [Shell Payload Generation & Delivery](https://tryhackme.com/room/shellgenerationdelivery?pathCode=jrpenetrationtester). Then write a "Metasploit and shells" note in 05-pentest in her own words.

- ☐ **Day 152.** [Host-Server Configuration Reviews](https://tryhackme.com/room/hostserverconfigurationreviews?pathCode=jrpenetrationtester).

- ☐ **Day 153, review.** No new rooms. Explain the stages of a pentest from recon to post-exploitation.

- ☐ **Day 154.** [Linux Privilege Escalation: Enumeration](https://tryhackme.com/room/linprivenum?pathCode=jrpenetrationtester).

- ☐ **Day 155.** [Linux Privilege Escalation: Basics](https://tryhackme.com/room/linprivbasics?pathCode=jrpenetrationtester).

- ☐ **Day 156.** [Linux Privilege Escalation: Automation](https://tryhackme.com/room/linprivautomation?pathCode=jrpenetrationtester).

- ☐ **Day 157.** [Windows Privilege Escalation](https://tryhackme.com/room/windowsprivesc20?pathCode=jrpenetrationtester).

- ☐ **Day 158, longer day.** [Jump](https://tryhackme.com/room/jump?pathCode=jrpenetrationtester) (a challenge). Then write a "Privilege escalation checklist" in 05-pentest.

- ☐ **Day 159.** [Windows Jump](https://tryhackme.com/room/windowsjump?pathCode=jrpenetrationtester) (a challenge).

- ☐ **Day 160, review.** No new rooms. Re-read her checklist and fix gaps.

## Track C: Penetration testing, part 6 (Days 161 to 180)

Focus: Active Directory basics, reporting, Python scripting, the path's challenges and the Day 180 checkpoint. If any room is locked behind a subscription, she skips it and moves on. Specialised-domain rooms (wireless, mobile, cloud, LLM pentesting, DevSecOps) are optional bonus work after Day 180.

- ☐ **Day 161.** [Active Directory Basics](https://tryhackme.com/room/winadbasicsrevamp?pathCode=jrpenetrationtester) and [Intro to AD Authentication](https://tryhackme.com/room/introtoactivedirectoryauthentication?pathCode=jrpenetrationtester).

- ☐ **Day 162.** [Intro to AD Breaching](https://tryhackme.com/room/introductiontoactivedirectorybreaching?pathCode=jrpenetrationtester) and [AD: Basic Enumeration](https://tryhackme.com/room/adbasicenumeration?pathCode=jrpenetrationtester).

- ☐ **Day 163.** [AD: Authenticated Enumeration](https://tryhackme.com/room/adauthenticatedenumeration?pathCode=jrpenetrationtester) and [Intro to Credential Harvesting](https://tryhackme.com/room/introtocredentialharvesting?pathCode=jrpenetrationtester).

- ☐ **Day 164.** [Intro to AD Lateral Movement](https://tryhackme.com/room/introductiontoadlateralmovement?pathCode=jrpenetrationtester).

- ☐ **Day 165.** [Proxy](https://tryhackme.com/room/proxychallenge?pathCode=jrpenetrationtester) and [Forward](https://tryhackme.com/room/forwardchallenge?pathCode=jrpenetrationtester) (challenges).

- ☐ **Day 166, longer day.** Write an "Active Directory attack path in my words" note in 05-pentest.

- ☐ **Day 167, review.** No new rooms. Explain how an attacker moves from a single account to wider access, and how a defender would notice.

- ☐ **Day 168.** [Planning and Scoping](https://tryhackme.com/room/planningandscoping?pathCode=jrpenetrationtester) and [Writing Pentest Reports](https://tryhackme.com/room/writingpentestreports?pathCode=jrpenetrationtester).

- ☐ **Day 169.** [Threat Modeling for Pentesters](https://tryhackme.com/room/threatmodelingforpentesters?pathCode=jrpenetrationtester) and [Re-Testing](https://tryhackme.com/room/retesting?pathCode=jrpenetrationtester).

- ☐ **Day 170.** [Python: Core Concepts](https://tryhackme.com/room/pythoncoreconcepts?pathCode=jrpenetrationtester) and [Python: Building Scripts](https://tryhackme.com/room/pythonbuildingscripts?pathCode=jrpenetrationtester).

- ☐ **Day 171.** [Python: Pentesting Scripts](https://tryhackme.com/room/pythonpentestingscripts?pathCode=jrpenetrationtester).

- ☐ **Day 172.** [Net Sec Challenge](https://tryhackme.com/room/netsecchallenge?pathCode=jrpenetrationtester).

- ☐ **Day 173.** [Interceptor](https://tryhackme.com/room/interceptor?pathCode=jrpenetrationtester).

- ☐ **Day 174, longer day.** Write one full pentest report for a challenge she solved, in 05-pentest, using the handbook's format: scope, method, findings, severity, evidence, remediation. No flags.

- ☐ **Day 175, review.** No new rooms. Re-read the report as if she were the client and fix gaps.

- ☐ **Day 176.** [Domino](https://tryhackme.com/room/domino?pathCode=jrpenetrationtester) (a challenge).

- ☐ **Day 177.** [Silent Monitor](https://tryhackme.com/room/silent-monitor?pathCode=jrpenetrationtester) (a challenge).

- ☐ **Day 178.** [Operation Promotion](https://tryhackme.com/room/operationpromotion?pathCode=jrpenetrationtester) (a challenge).

- ☐ **Day 179.** [Operation Coldstart](https://tryhackme.com/room/operationcoldstart?pathCode=jrpenetrationtester) (a challenge). If she has time, [Dead Drop](https://tryhackme.com/room/dead-drop?pathCode=jrpenetrationtester) too.

- ☐ **Day 180, checkpoint.** Take the handbook's 30-question test again, timed to 35 minutes (target 26 or more), and update the main README with a pentesting section. She ticks: path mostly done, 4 or more reports in 05-pentest, test score 26 or more. Then go to Days 181 to 210.

## Days 181 to 210: Portfolio v1, resume and LinkedIn (all tracks)

From here the plan is weekly, because she now works on her own track. Every day she still does her habit: at least 30 minutes of lab practice (a TryHackMe free room, a Bandit or Natas level, a PortSwigger lab, or a CyberDefenders challenge) plus 5 lines of notes. This stage turns her work into something a recruiter can see.

- ☐ **Days 181 to 187, GitHub.** Create a profile README (a public repo named exactly like her GitHub username) with a short intro, her track, her three best projects and her contact email. Pin her best repositories. Check every project folder against the Day 91 README template and fill the gaps. Check again that no passwords, flags, private keys or personal data are in any file or old commit.

- ☐ **Days 188 to 194, resume.** Write a one-page resume: header, a two-line summary, skills she can actually demonstrate, projects (3 to 4, each with one result-focused line), education, and certificates of completion from TryHackMe or Cisco. Use bullets that say what she built and what it showed (see the templates near the end of this doc). She never lists a tool or skill she cannot explain.

- ☐ **Days 195 to 201, LinkedIn.** Fill in her profile: a clear headline (for example "Cybersecurity student | SOC and incident response"), an About section of 4 to 5 lines, her projects with the GitHub links, and her skills. Ask 2 people (a teacher and a friend) to read it and tell her what is unclear.

- ☐ **Days 202 to 208, portfolio PDF.** Make a 3 to 5 page PDF: one page about her, her top three projects each with a screenshot and a short summary, her CTF and TryHackMe profile links, and her contact details. Save it in her repo's root.

- ☐ **Days 209 and 210, self-score.** Score herself with the 100-point rubric near the end of this doc and write down her weakest area. That area is her focus for the next 30 days.

## Days 211 to 240: CTFs and practice

Goal: a visible practice record. The handbook's target is at least 30 challenges attempted and at least 10 original write-ups. She never posts flags, and she follows each platform's and competition's rules.

- ☐ **Days 211 to 217, picoCTF.** Solve 10 challenges across at least three categories (General Skills, Cryptography, Web Exploitation, Forensics, Reverse Engineering) on [picoCTF](https://picoctf.org/). Write up 3 of them in CTF-writeups/picoCTF.

- ☐ **Days 218 to 224, her first live CTF.** Find a beginner-friendly upcoming competition on [CTFtime](https://ctftime.org/) (look for ones with low weight and a beginner label) and take part, alone or with friends. Afterwards, write up one challenge she solved and one she did not and what she learned.

- ☐ **Days 225 to 231, track practice.** Track A: five more free challenges on [CyberDefenders](https://cyberdefenders.org/) or [Blue Team Labs Online](https://blueteamlabs.online/). Track B: five more PortSwigger labs from the [all labs list](https://portswigger.net/web-security/all-labs), or more Natas levels. Track C: the free Starting Point machines on [Hack The Box](https://www.hackthebox.com/hacker/htb-for-beginners), a guided way to practise.

- ☐ **Days 232 to 238, write-ups.** Finish at least 10 original write-ups in total in CTF-writeups, with her own explanations and screenshots. Add a short README listing every challenge she solved.

- ☐ **Days 239 and 240, check.** Count: 30 or more challenges attempted, 10 or more write-ups. Add her picoCTF, TryHackMe and Hack The Box or CyberDefenders profile links to her main README and LinkedIn.

## Days 241 to 270: Security+ vocabulary and knowledge checks

Goal: certification-level vocabulary at no cost. She uses Professor Messer's free [Security+ video course](https://www.professormesser.com/security-plus/sy0-701/sy0-701-video/sy0-701-comptia-security-plus-course/) (121 videos) together with the free [exam objectives](https://www.professormesser.com/objectives) as a checklist, and she has already watched about 40 of these videos in Phases 2 and 3. The exam itself costs money, so she decides on Day 270 whether an employer or internship requires it. Professor Messer now also offers a newer exam version, so before booking anything she checks which version the exam currently uses.

- ☐ **Days 241 to 247, Section 1 and 2.** Watch the General Security Concepts videos and the Threats, Vulnerabilities and Mitigations videos she has not seen yet. After each video, tick the matching line in the exam objectives and write 3 lines in her notes.

- ☐ **Days 248 to 254, Section 3.** Watch the Security Architecture videos. Write a one-page summary of cloud, network and data protection concepts in her own words.

- ☐ **Days 255 to 261, Section 4.** Watch the Security Operations videos she has not seen. Link each concept to something she did in her track (for example, SIEM to her Wazuh lab or log script).

- ☐ **Days 262 to 266, Section 5.** Watch the Security Program Management and Oversight videos (policy, risk, compliance, audits, awareness). She skips nothing here: employers ask about these in interviews.

- ☐ **Days 267 to 269, test.** Take the handbook's 30-question test again (target 27 or more) and answer 20 of the exam objectives' topics out loud without notes.

- ☐ **Day 270, decision.** Write down in her repo which topics she is still weak at, and whether she will take an exam later (and which).

## Days 271 to 300: Second major project and community

Goal: one larger project that shows she can build, plus people who know her work. She picks the project for her track.

- **Track A, SOC:** a "Detection and response" project. Extend her Wazuh lab with one custom detection rule (using the [Wazuh documentation](https://documentation.wazuh.com/current/)), test it on machines she owns, and upgrade her Python log script to flag any IP with several failed logins and write a CSV report.

- **Track B, web security:** a "Secure API and its tests" project. Build a small login-protected REST API in Python (a small web framework is fine), test it against the [OWASP API Security Top 10](https://owasp.org/API-Security/), fix what she finds, retest and write the remediation report.

- **Track C, penetration testing:** a "Two full pentest reports" project. Pick two free machines on [Hack The Box Starting Point](https://www.hackthebox.com/hacker/htb-for-beginners) or TryHackMe rooms she has not solved, and write complete, professional reports for both.

- ☐ **Days 271 to 277, plan.** Write the project plan in her repo: problem, objective, tools, the steps and what will count as finished. Set up the folder with the Day 91 README template.

- ☐ **Days 278 to 290, build.** Work on the project a little every day. Take screenshots as she goes.

- ☐ **Days 291 to 297, document.** Write the full README with findings, security impact and remediation, plus the lessons learned. Run the secrets check.

- ☐ **Days 298 to 300, share.** Present the project for 10 minutes to her college security club or a friend group and write down the questions she could not answer.

- ☐ **Community, in parallel.** Find her local [OWASP chapter](https://owasp.org/chapters/) or a college security club and attend one meeting. Join the [TryHackMe Discord](https://discord.com/invite/tryhackme) or the [Professor Messer Discord](https://discord.gg/dtf4uQPDZq) and ask one good question a week.

## Days 301 to 330: Interview preparation

Goal: explain her knowledge and her work clearly under pressure. Recruiters test networking, Linux and Windows, security fundamentals, programming, tools, troubleshooting, scenario thinking and communication.

- ☐ **Days 301 to 307, networking and operating systems.** From her own cheat sheets, write 20 likely questions (for example: what happens when you type a URL into a browser, TCP vs UDP, what DNS does, Linux file permissions, where Windows keeps logs). Answer each out loud in under one minute, then check the notes.

- ☐ **Days 308 to 314, security fundamentals and scenarios.** Practise: the CIA triad, hashing vs encryption, MFA, phishing, SQL injection vs XSS and how to fix each. Then three scenario questions for her track. Track A: "An alert shows 15 failed logins from one IP. What do you do?" Track B: "How would you test a login page in an authorised lab?" Track C: "Walk me through a penetration test from scoping to report."

- ☐ **Days 315 to 321, project walkthroughs.** For each of her top three projects, rehearse a two-minute explanation: the problem, what she built or found, the result and what she would do differently. Practise saying "I do not know that yet, but here is how I would find out".

- ☐ **Days 322 to 328, mock interviews.** Do at least two mock interviews with a friend or teacher, and one practice round with an AI mentor using a prompt like: "Act as a cybersecurity interviewer. Ask me one question at a time on [topic], wait for my answer, then tell me what was strong and what was weak." She never uploads confidential data, never pastes passwords or keys, and checks anything the AI says about security instead of trusting it.

- ☐ **Days 329 and 330, test.** Take the handbook's 30-question test (target 27 or more) and redo her track's mock assessment under a timer. Refresh her portfolio PDF with her latest projects.

## Days 331 to 365: The application sprint

Goal: applications sent, with her proof ready. This follows the handbook's 30-day pre-application sprint, with five extra days for follow-ups. If a suitable internship opens earlier, she applies right away: the sprint is preparation, not a reason to delay. Many internships start in 2028, so applications sent now are on time.

- ☐ **Days 331 to 333.** Revise networking and Linux from her own cheat sheets.

- ☐ **Days 334 to 336.** Revise security fundamentals and her track's core topics.

- ☐ **Days 337 to 339.** Solve 5 CTF challenges and write up the best one.

- ☐ **Days 340 to 342.** Complete 3 role-specific labs: Track A on CyberDefenders or the SOC Level 1 path, Track B on PortSwigger, Track C on TryHackMe or Hack The Box Starting Point.

- ☐ **Days 343 to 345.** Improve her main project: fix the README, add screenshots, check the secrets.

- ☐ **Days 346 to 348.** Polish one professional report so it is her best piece of writing.

- ☐ **Days 349 and 350.** Take a timed knowledge test (30 questions, 35 minutes).

- ☐ **Days 351 to 353.** Do the practical mock assessment for her role again, under a timer.

- ☐ **Days 354 and 355.** Final polish of GitHub and LinkedIn.

- ☐ **Days 356 and 357.** Final check of the one-page resume. Each line must be true and explainable.

- ☐ **Day 358.** Practise a technical interview with a friend or teacher.

- ☐ **Day 359.** Find 15 relevant internship openings (LinkedIn jobs, Internshala, company career pages and her college placement cell). Put them in a table: company, role, link, deadline, how well she matches. Apply when she meets about 70 percent of the requirements.

- ☐ **Days 360 to 362.** Send the first targeted applications. For each, tailor the resume and use the recruiter message template near the end of this doc.

- ☐ **Days 363 and 364.** Send the remaining applications. Note each date so she can follow up politely after one week.

- ☐ **Day 365, retrospective.** Write a one-page note in her repo: what she has learned, what she is proud of, what she will do next year (summer internship, a certification if she decides to, an advanced track).

## Portfolio readiness: the 14-point checklist and 100-point score

She uses these checks from Day 210 onward, and again before she sends applications. They are self-assessment standards from the handbook, not an employer's official cut-off.

**The 14-point checklist**

- ☐ Professional GitHub profile created

- ☐ One-page cybersecurity resume prepared

- ☐ Networking fundamentals assessment completed

- ☐ Linux fundamentals assessment completed

- ☐ At least 30 CTF challenges attempted

- ☐ At least 10 original CTF write-ups prepared

- ☐ Three substantial practical projects completed

- ☐ One specialisation-specific major project completed

- ☐ One professional security report prepared

- ☐ One timed knowledge assessment completed

- ☐ One practical mock assessment completed

- ☐ LinkedIn profile updated

- ☐ All projects checked for secrets and private information

- ☐ Able to explain every project independently

**The 100-point score.** She gives herself marks in each area, honestly:

| Area | Marks |
| --- | --- |
| Networking and operating systems | 15 |
| Cybersecurity fundamentals | 10 |
| Practical tools and lab skills | 15 |
| Specialisation knowledge | 15 |
| Quality of projects | 20 |
| Technical reports and documentation | 10 |
| Problem-solving and communication | 10 |
| Ethical and professional practices | 5 |
| Total | 100 |

Target: at least 75, with no major weakness in her chosen track. Whichever area scores lowest becomes the focus of her next 30 days.

## Resume, LinkedIn and recruiter templates

**Resume.** One page, in this order: name and contact, a two-line summary, skills she can demonstrate, projects, education, certificates of completion, links (GitHub, LinkedIn). Write what she built and what it showed, never a bare tool name. Use a bullet only if she can explain it fully in an interview.

**Example bullets (use only what is true for her):**

- Track A: Built a Wazuh-based mini SOC lab on two virtual machines and documented triage notes for repeated failed-login alerts.

- Track A: Wrote a Python log analyser that counts failed logins per IP address and produces a structured investigation report.

- Track B: Carried out authorised web application security assessments in OWASP Juice Shop, documenting injection, authentication and access-control issues with remediation advice.

- Track C: Wrote professional penetration test reports for lab machines, covering scope, findings, severity, evidence and fixes.

- Everyone: Solved 30 or more CTF challenges on picoCTF and wrote 10 original write-ups explaining the approach and the lesson.

**LinkedIn.** A clear headline such as "Computer Science student | SOC analysis and incident response" (or "web application security", or "penetration testing"). An About section of 4 to 5 lines: what she is studying, what she has practised, one project in a sentence and what role she is looking for. Add her projects with links, then list her skills.

**Recruiter message.** She sends it with her resume, GitHub and LinkedIn links, and changes the details for every company:

```text
Subject: Application for Cybersecurity Internship - [Your Name]Dear Hiring Team,I am a [year] student of [course] at [college], and I have been buildingpractical skills in [SOC analysis / web security / penetration testing].I have completed hands-on labs and documented my projects and reportson GitHub, including [one specific project].I would like to apply for the [role] internship at [company], where I cancontribute and learn from your team.Resume: [link]GitHub: [link]LinkedIn: [link]Thank you for your time.Regards,[Your Name]
```

## Day 365 final check

By the end of the year she should be able to tick all of these honestly:

- ☐ I can explain how the internet, the web and my track's main tools work, without notes.

- ☐ My GitHub has at least 3 projects, 10 or more CTF write-ups, and 5 or more reports, all with READMEs and no secrets.

- ☐ My one-page resume, LinkedIn profile and portfolio PDF are finished and every claim is true.

- ☐ I scored 75 or more on the 100-point portfolio score and 27 or more on the 30-question test.

- ☐ I have sent at least 15 targeted applications and noted when to follow up.

- ☐ I keep a daily or weekly practice habit and I write up what I learn.

**What comes next (year 3 and beyond).**

- Keep applying and interview for internships. Each rejection is useful feedback: she writes down what to improve.

- Go deeper in her track: the TryHackMe SOC Level 2 and advanced paths for Track A, the Web Application Pentesting path for Track B, and Active Directory and the Offensive Pentesting path for Track C (all in the [TryHackMe path list](https://tryhackme.com/hacktivities?tab=paths)).

- Decide on certifications only when a role or employer needs one. Professional certifications cost money; her free portfolio is the proof she has now.

- Mentor a junior: teaching her first-year friends this plan is the best way to lock in her own knowledge.
