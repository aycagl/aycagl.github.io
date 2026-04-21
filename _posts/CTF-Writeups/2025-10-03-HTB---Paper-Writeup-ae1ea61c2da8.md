---
title: HTB — Paper Writeup

date: '2025-10-03T12:50:28.950Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - HackTheBox
header:
  # image: /assets/images/CTF-Writeups/1__nJ5MKw__oG9RSRQsCmgXocg.png
  teaser: /assets/images/CTF-Writeups/1__nJ5MKw__oG9RSRQsCmgXocg.png
---

In this article, I am writing the solution for the Paper machine in HackTheBox.

Enjoy reading!


We start with an Nmap scan. The results show three open ports: 22, 80 and 443.

![](/assets/images/CTF-Writeups/1__YJ4Oj__ewgvO__gEDWZPly1Q.jpeg)

Since we don’t have any credentials, we skip SSH for now. Visiting the website, we see the default HTTP server test page. The same page is served on both 80 and 443.

![](/assets/images/CTF-Writeups/1__SFST__qhULc9HSL0s99bq4A.jpeg)

Checking whether Apache 2.4.37 has anything exploitable doesn’t yield anything useful. Inspecting requests in BurpSuite, we notice an unusual header: `X-Backend-Server`. This indicates information leakage about the system.

![](/assets/images/CTF-Writeups/1__g7uRq__ZA3EXdda4RcRVSAg.jpeg)

We add the value “office.paper” from that header to `/etc/hosts`. After revisiting the site, we land on a paper company’s page.

![](/assets/images/CTF-Writeups/1__JtAJOdTr8jjIiNYrBBjVEg.jpeg)

Reviewing the site, under the “Feeling Alone!” post we find a comment by user “nick” mentioning there is secret content in drafts. This tells us we should look for some kind of draft.

![](/assets/images/CTF-Writeups/1__VGLQzsSJjMvLJWzidJdCGw.jpeg)

Running Gobuster for directory enumeration, we discover a useful path: `wp-admin`.

![](/assets/images/CTF-Writeups/1__p____MPrZxYNkf7SCHAj0fZA.jpeg)

This confirms the target is running WordPress.

![](/assets/images/CTF-Writeups/1__sZ4SQqBo1L0r1RMzLvAAzg.jpeg)

Because WordPress often exposes vulnerabilities, we first run WPScan to fingerprint it. The result shows WordPress version 5.2.3.

![](/assets/images/CTF-Writeups/1__4HXfiOkSjJIurjMUaARVbg.jpeg)

Researching online, we find an Exploit-DB entry affecting this version (CVE-2019–17671). Appending `?static=1` to a WordPress URL reveals hidden content on the page—exactly what the earlier comment suggested about draft “secret content.”

![](/assets/images/CTF-Writeups/1__wJI3EhCVSLKMrmGs1sltZQ.jpeg)

From the hidden content, we obtain a secret registration URL.

![](/assets/images/CTF-Writeups/1__IbvzZRNxdhkgztraQ__SyFA.jpeg)

Before visiting the URL, we also add “chat.office.paper” to `/etc/hosts`. When we browse to the URL, we’re presented with RocketChat. We register using random information.

![](/assets/images/CTF-Writeups/1__TjOh0iFrZeusjJZ98GqQUA.jpeg)

Once inside, after poking around the chat a bit, we find conversations under `#general`. There we see a bot named “recyclops” in service.

![](/assets/images/CTF-Writeups/1__zfiU9o09Z6DUKc4ruV__xxQ.jpeg)

The recyclops bot works by listing and reading content. While exploring user `dwight`’s directories, a folder named `hubot` catches our attention.

![](/assets/images/CTF-Writeups/1__mH0PPXjKNGIHTnKc__1__MlQ.jpeg)

Browsing that directory, `.env` stands out as a potential source of environment secrets.

![](/assets/images/CTF-Writeups/1__EAtmYZagbrFVaX0M__B3QKw.jpeg)

Inside `/dwight/hubot/.env` we find a password. We try password reuse over SSH.

![](/assets/images/CTF-Writeups/1__ShTwMy1FVeYXarlt9or3eg.jpeg)

Logging in via SSH as user `dwight` succeeds. From there, we obtain `user.txt`.

![](/assets/images/CTF-Writeups/1__qRRiNnOKuBcrorCP9Rtmgg.jpeg)

**PRIVILEGE ESCALATION**

To escalate privileges, we first check for binaries we can run with sudo. Since user `dwight` has no sudo rights, we get nowhere with that. At this stage, we pivot to LinPEAS to hunt for local privilege escalation opportunities.

We spin up a simple Python HTTP server on our machine and have the target download `linpeas.sh`. We then run `./linpeas.sh`. The most striking finding is a direct hit: the system appears vulnerable to CVE-2021-3560.

![](/assets/images/CTF-Writeups/1__idArs6T7NJF4PPZXqGgPvA.jpeg)

Looking into it, the issue is due to a vulnerable Polkit version. In short, Polkit is an authorization framework on Linux that decides whether unprivileged users may perform certain administrative actions. It’s similar in purpose to sudo but operates differently.

![](/assets/images/CTF-Writeups/1__oIOQWitHBsaQJvGgEq1bWg.jpeg)

Consulting the exploit on Exploit-DB, we see that the script abuses the timing bug in CVE-2021–3560 to create an administrator account over DBus without proper authentication, sets its password and effectively gives the attacker root privileges. After running the exploit on the system, we observe a new user “hacked” (username: `hacked`, password: `password`).

![](/assets/images/CTF-Writeups/1__lAxPUymfF7wEVHlJzHZTtw.jpeg)

From user `hacked`, we run `sudo su` to switch to root and capture the root flag.

![](/assets/images/CTF-Writeups/1__CH1BsFWqES1tochKoYLnAw.jpeg)