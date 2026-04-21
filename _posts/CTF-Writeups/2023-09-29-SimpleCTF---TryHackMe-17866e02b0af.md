---
title: SimpleCTF — TryHackMe

date: '2023-09-29T14:38:37.830Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__aC9T__da0SKiPZnlqlCeOjg.jpeg
  teaser: /assets/images/CTF-Writeups/1__aC9T__da0SKiPZnlqlCeOjg.jpeg
---

Hi everyone,  
In this article, I wrote the solution for the Tryhackme room named SimpleCTF. You can access the room through the following link:

[**TryHackMe | Simple CTF**  
_Beginniner level CTF with an ubuntu box, find the credentials to login and capture the user and root flags._tryhackme.com](https://tryhackme.com/room/simplectf "https://tryhackme.com/room/simplectf")[](https://tryhackme.com/room/simplectf)


First, we begin with nmap scan. The -sV parameter stands for version, the -sC parameter stands for scripts, and the -T4 parameter represents speed.

![](/assets/images/CTF-Writeups/1__p3sX5LfVtDl5UTqr3e75Lw.jpeg)

According to the scan results, ports 21 (ftp), 80 (http), and 2222 (ssh) appear to be open. Additionally, we notice that there is a “robots.txt” file under port 80. Let’s start by accessing the web page.

![](/assets/images/CTF-Writeups/1__vHHfqbvwunRQgMBX6yjgdg.jpeg)

We encounter the default page. Let’s check the robots.txt we found through the Nmap scan.

![](/assets/images/CTF-Writeups/1____L0sbEvsL8ehjbOYBq62xQ.jpeg)

We may not find useful information here. Before proceeding further on the web page, let’s take a look at the open port 21 (ftp) to see if there’s anything interesting.

We connect anonymously to the ftp port and find a file named “ForMitch.txt” inside. Let’s retrieve the file to our system using the “get” command and take a look inside.

![](/assets/images/CTF-Writeups/1__H2Zdf1BpyVHiD__QGnQj1Mw.jpeg)
![](/assets/images/CTF-Writeups/1__FDgacPKxkCodWIQJwdHJow.jpeg)

From here, we learn that the user named Mitch has a weak password. We will use this information.

To check if there are any other directories on the web page, we can use gobuster. We find a directory named “/simple.”

![](/assets/images/CTF-Writeups/1__7OhffhTsbRoN0yJGx6w04Q.jpeg)

When we go into the “/simple” directory, we encounter a page. Upon closer inspection of the page, we can see version information.

![](/assets/images/CTF-Writeups/1__btTPzmSx7__TgmgekfM2mNQ.jpeg)
![](/assets/images/CTF-Writeups/1__T6Izr__t4PZst3tcQOhDLfA.jpeg)

Let’s check if there are any exploits for this version using “exploit.db.” This site is a large database containing many exploit details.

![](/assets/images/CTF-Writeups/1__u39E7SNUJAN0SxW1K2nBPw.jpeg)

We obtain an SQL Injection exploit for the CMS. Let’s examine the exploit code.

![](/assets/images/CTF-Writeups/1__4PgVbOy1LJS43CCBxWK2rA.jpeg)

We see that the “-u” parameter is for the URL, the “-w” parameter is for the wordlist, and the “-c” parameter indicates that it cracks passwords. This means it will crack the password for us.

The exploit we found is written in Python 2. Since we are trying to run a Python 2 script in a Python 3 environment, we will encounter an error. To solve this, I used a tool called “2to3” to convert the Python 2 script to Python 3. I first install the tool and then perform the conversion.

![](/assets/images/CTF-Writeups/1__XLFRaLlfiaCGc5m8njiVFA.jpeg)
![](/assets/images/CTF-Writeups/1__0ZZhluDA0dcyYGAwLSj45w.jpeg)

After entering the required parameter information, I start the password cracking process.

![](/assets/images/CTF-Writeups/1__4w4cp25TvcMGHm4cMuyyjw.jpeg)

When we run this code, we should obtain the username “Mitch” and the password “secret.” We can use this password information to log into the system. We will use the SSH service on port 2222, which is open according to the Nmap scan. Normally, SSH runs on port 22, but here it is configured differently, so I specify the port.

![](/assets/images/CTF-Writeups/1__I__QyE__iQh59zc03sVLhKpg.jpeg)

In the end, I successfully log into the system as the user “mitch” and obtain our first flag from the “user.txt” file!

While exploring the system further, I come across a file named “sunbath” but receive a “Permission Denied” error. To overcome this, I need to become the root user. I check if there is a sudo file I can use on the system using the “sudo -l” command.

![](/assets/images/CTF-Writeups/1__fRO5nnGhMnwo__rhUalD71w.jpeg)

Upon searching for the output on the “Gtfobins” website, I find the relevant command.

![](/assets/images/CTF-Writeups/1__tH__c8rvZjB4mi__CMlsGCnQ.jpeg)

When I run the command, I elevate to the root user in the system. I use the “find” command to locate the “root.txt” file. The result: we obtain the root flag information!

![](/assets/images/CTF-Writeups/1__RoJmdXODgoTV__VnXn5P9fg.jpeg)

See you in other solutions!