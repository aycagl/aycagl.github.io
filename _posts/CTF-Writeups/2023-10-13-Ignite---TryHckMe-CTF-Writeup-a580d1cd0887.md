---
title: Ignite — TryHckMe CTF Writeup

date: '2023-10-13T14:08:54.828Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__kP5PV6aj54pplFijyDJ7Wg.png
  teaser: /assets/images/CTF-Writeups/1__kP5PV6aj54pplFijyDJ7Wg.png
---

Hi everyone,

In this article, I’m sharing the solution for the TryHackMe room called Ignite. Here’s the room’s link:

[**TryHackMe | Ignite**  
_A new start-up has a few issues with their web server._tryhackme.com](https://tryhackme.com/room/ignite "https://tryhackme.com/room/ignite")[](https://tryhackme.com/room/ignite)


**User Flag**

First, we initiate a scan using the nmap tool.

![](/assets/images/CTF-Writeups/1__d91DCwbeeCUUETRS3JINnQ.png)

Based on the scan results, only one port is open: port 80, which is the HTTP port. Additionally, we observe the presence of a file named “robots.txt” and a “/fuel/” directory on the web page. Let’s start by visiting the web page.

![](/assets/images/CTF-Writeups/1__KgWr8__Szaz4InaWTjUDBXw.png)

On the web page, we encounter Fuel CMS interface, and we can see that its version is 1.4. Let’s explore the page a bit more.

![](/assets/images/CTF-Writeups/1__zGNnzVzNF0PeSWv5a4b0PA.png)

We find credentials for the given address. We had also found the “/fuel/” directory in the nmap scan results. Let’s navigate to the provided address.

![](/assets/images/CTF-Writeups/1__9HNKQhFWFWF9Q__QbT1nSWQ.png)

We come across a login screen. Let’s log in to the system using the username and password we found earlier.

We are presented with the page as shown in the image below.

![](/assets/images/CTF-Writeups/1__WE0mZDed8JQE1h0evkqv3Q.png)

While navigating this page, we don’t find any useful information. Let’s recall that we found Fuel CMS version 1.4. Now, let’s investigate if there is any exploit available for this version.

![](/assets/images/CTF-Writeups/1__00pZvZ1enSvz9Y3eD9coJA.png)

We find a remote code execution vulnerability that works in Fuel CMS 1.4.1 version on [Exploit DB](https://www.exploit-db.com/exploits/50477). With this RCE vulnerability, we can execute code on the target system from our own terminal. When examining the vulnerability code, we can easily see that it is Python code. What we need to do is copy the code and save it on our system. When doing this, we need to replace the machine’s IP address, as indicated in the image below.

![](/assets/images/CTF-Writeups/1__6__gu70ss9Y25bpQJzosSRQ.png)

Next, by running the following command in our terminal, we gain the ability to execute remote commands:

![](/assets/images/CTF-Writeups/1__Np__K63U8UH3YOI9M__g5vDA.png)

Now that we can execute code remotely on the system, it’s time to exploit. To do this, we will obtain a reverse shell using netcat. First, let’s set up a netcat listener in our own terminal.

![](/assets/images/CTF-Writeups/1__TS480QFpdGnUj1b5P1h7IQ.png)

Then, by modifying the netcat reverse shell command that we found on the [pentestmonkey](https://pentestmonkey.net/cheat-sheet/shells/reverse-shell-cheat-sheet) site, we enter the target system remotely.

![](/assets/images/CTF-Writeups/1__ONEbewJaCVNdBv059jWiFw.png)
![](/assets/images/CTF-Writeups/1__R8Ba3Gax5opdFBFfJ05lTw.png)

Back in our terminal, we can see that we have gained access to the system. Let’s start by retrieving the user flag.

![](/assets/images/CTF-Writeups/1__5FDAKZ0yVtH0xzoxdWHkhQ.png)
![](/assets/images/CTF-Writeups/1__Gh0yg1mhmcKKWKQlD__Al5Q.png)

**Root flag**

Now, it’s time for privilege escalation! If we examine the website more carefully, we can see that we have access to the database information, including username and password details.

![](/assets/images/CTF-Writeups/1__QrUg4QQpzT8y36CXSopXeg.png)

Let’s use the “cat” command to look into the database file.

![](/assets/images/CTF-Writeups/1__FFcw__1vMaKciZG5nJZr7Dg.png)
![](/assets/images/CTF-Writeups/1__ktLTvAwEZCcVW__JS1wR0uA.png)

We’ve found the password for root! We can now become the root user. We switch users and enter the password using the “su” command.

![](/assets/images/CTF-Writeups/1__qud6XvqYHh31GAiU__v__0rg.png)

Here, we encountered an error. Currently, we have an unstable shell, so we’re not in the terminal. To transition to a stable terminal, let’s run the following Python command:

![](/assets/images/CTF-Writeups/1__SY46Sg__YuVsPJlLdzy7S2w.png)

Now, we can elevate to the root user. We enter the password and, after some exploration, access the root flag.

![](/assets/images/CTF-Writeups/1__OFkyDUsMt5i92ZTlA6QjkQ.png)

Thank you for reading. See you in the next solutions!