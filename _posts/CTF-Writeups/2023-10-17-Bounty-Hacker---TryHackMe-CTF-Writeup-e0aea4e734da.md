---
title: Bounty Hacker — TryHackMe CTF Writeup

date: '2023-10-17T18:27:58.636Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__1mtQwkgfzGNK8xB5RxWY5A.jpeg
  teaser: /assets/images/CTF-Writeups/1__1mtQwkgfzGNK8xB5RxWY5A.jpeg
---

Hi everyone,

In this article, I am providing you with the solution for the TryHackMe room called BountyHacker. Room link:

[**TryHackMe | Bounty Hacker**  
_You talked a big game about being the most elite hacker in the solar system. Prove it and claim your right to the…_tryhackme.com](https://tryhackme.com/room/cowboyhacker "https://tryhackme.com/room/cowboyhacker")[](https://tryhackme.com/room/cowboyhacker)


Enjoy your reading!

#### User Flag

First, we start with nmap scan. We use the _\-sV_ parameter to obtain version information and _\-sC_ parameter to gather script information._\-T4_ parameter is used to increase the scanning speed.

![](/assets/images/CTF-Writeups/1__zuXHOwCoJhxVjn6AG7DJzw.png)

According to the scan results, three ports are open: 21 for FTP, 22 for SSH, and 80 for HTTP. Additionally, we see that anonymous login is allowed on the FTP port. Before we continue, let’s visit the web page.

![](/assets/images/CTF-Writeups/1__AcXOnkcoUPhu__Qnb__xwHAQ.png)

We do not find any useful information on the web page. Let’s connect to the FTP port based on the nmap results. After establishing the connection, don’t forget to switch to active mode by typing “_passive_.”

![](/assets/images/CTF-Writeups/1__ispvEVu0uBRGbuBiZ5xX__Q.png)

We come across two files named “locks.txt” and “task.txt.” Let’s download these files to our system using the “_get_” command and then terminate the FTP connection.

![](/assets/images/CTF-Writeups/1__vZm9ZnmkhweONv1U8nTBTg.png)

Let’s take a look at the contents of the files one by one. In the “task.txt” file, we find a message from someone named “**lin**”.

![](/assets/images/CTF-Writeups/1__LeYc0cHQjy2TNAnnaxsNGA.png)

In the “locks.txt” file, we find some passwords. It may contain the password for the “lin” user we found. Let’s use the **Hydra** tool to crack the password.

![](/assets/images/CTF-Writeups/1__wo3MBv0zJPOi1c4fekfFEw.png)

When using the Hydra tool, we use the “_\-l_” parameter for the username and the “_\-P_” parameter for the password list. Remember that port 22 for SSH is also open. Our goal is to establish SSH connection with the password we found.

![](/assets/images/CTF-Writeups/1__3enlYP3FqQ__1pw3__Fe2O4A.png)

Voila! We’ve found the password for the “lin” user. Now it’s time to make the SSH connection.

![](/assets/images/CTF-Writeups/1__MFl6kwH6tj6o4RT3fhUmvQ.png)

In the Desktop directory, we obtain our first flag information with “user.txt.”

![](/assets/images/CTF-Writeups/1__50m5ADstMi52uRn171HObw.png)

#### Root Flag

Let’s examine the sudo files for privilege escalation. To do this, we use the “_sudo -l_” command.

![](/assets/images/CTF-Writeups/1__vKD5QJWcNS__a3rSUVxKqJQ.png)

We can see that we have sudo privileges on the /bin/tar file. Let’s look at the sudo command on the [Gtfobins](https://gtfobins.github.io/gtfobins/tar/) page:

![](/assets/images/CTF-Writeups/1__8bdWxjVig8qwEfSiWTxPtQ.png)

Let’s execute the command we found. We have escalated to the root user!

![](/assets/images/CTF-Writeups/1__lMeWPDp9CBF__ijkX7d6umw.png)

We reach the “root.txt” file under the root directory. From this file, we obtain our final flag information!

![](/assets/images/CTF-Writeups/1__BafI5w5XTeJJBwOARPWT__w.png)

Thank you for reading. See you in the next solutions!