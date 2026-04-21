---
title: Wgel CTF — TryHackMe Writeup

date: '2023-10-04T18:03:52.356Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__9KMPqKSdyQRLhgsxb07Y6w.png
  teaser: /assets/images/CTF-Writeups/1__9KMPqKSdyQRLhgsxb07Y6w.png
---

Hi everyone,

In this article, I will write the solution for the TryHackMe room called Wgel CTF. The room’s link is:

[**TryHackMe | Wgel CTF**  
_Can you exfiltrate the root flag?_tryhackme.com](https://tryhackme.com/room/wgelctf "https://tryhackme.com/room/wgelctf")[](https://tryhackme.com/room/wgelctf)


Firstly, we start with nmap scan.

![](/assets/images/CTF-Writeups/1__7Xm1EeY60DO98sSLFAlxmA.png)

According to the scan results, 2 ports are open: 22 ssh and 80 http. It seems that the web page displays the Ubuntu default page. Let’s inspect the page source.

![](/assets/images/CTF-Writeups/1__7Bl63eKkdky0FHC0p8yQ4g.png)

We notice a note written to a person named _Jessie_ somewhere in the page source. This username might be useful. Keep it in mind.

We perform a scan using the gobuster tool for the web page.

![](/assets/images/CTF-Writeups/1__dpvgeJBFsZbmRzdEUu5zcw.png)

A directory named “/sitemap” stands out. Let’s check it:

![](/assets/images/CTF-Writeups/1__xctO3VudspiX96CC7__nAkQ.png)

Upon inspecting the page, we don’t find any useful information. Since the page consists of many components, let’s try searching under the “/sitemap” directory. To do this, I’m using gobuster again, but this time, I’m scanning for a specific directory.

![](/assets/images/CTF-Writeups/1____Zy8Pb2pHRqG48QpRJriYQ.png)

One of the notable results is “/sitemap/.ssh.” Let’s take a look at it:

![](/assets/images/CTF-Writeups/1__K3vaPnAUK9YVrFyMVHNhjQ.png)

Here, we come across an “id\_rsa” key. The “id\_rsa” key is a private key that provides SSH authentication. With this key, we can establish SSH connection without entering a password. To do this, firstly, copy the content inside from the beginning and save it on our own machine.

![](/assets/images/CTF-Writeups/1__xDJrJ2n5SP7__CEJEy3aEEQ.png)
![](/assets/images/CTF-Writeups/1__W__bad9xxcgcX9mU8PgLZmg.png)

Then, using the previously found username and the “id\_rsa” key information, we establish SSH connection.

![](/assets/images/CTF-Writeups/1__x5iFWNAs5I73mxhv23rR9g.png)

We encounter a warning here. Since the “id\_rsa” key is private, it should not be accessible by others. Therefore, we change the permissions of our file.

Then, we access the system via the SSH connection.

![](/assets/images/CTF-Writeups/1__PXMt____aDRZAtTMUB77EyjQ.png)
![](/assets/images/CTF-Writeups/1__jOQ__Ld6Y7__5FzKCzvoyx6Q.png)

The User flag is in front of us!

Next is the root flag information. I check if there is a file I can run with sudo privileges on the system.

![](/assets/images/CTF-Writeups/1__mrrZaLF8qJJAkmEEx6srJw.png)

We see that we can run “_/usr/bin/wget_” with root privileges. Let’s research this on the internet.

![](/assets/images/CTF-Writeups/1__ZssbS3owgBqW26aiU8FdLg.png)

We can find the exploit information on the [Gtfobins](https://gtfobins.github.io/gtfobins/wget/) page. According to this, we can use the wget command to retrieve any file from the system. For this purpose, I open a netcat listener in my own terminal.

![](/assets/images/CTF-Writeups/1__V05wdvTz3kj14RfEMorkJg.png)

Then, I write the command I found in the exploit and execute it, adding my own machine’s IP address at the end.

![](/assets/images/CTF-Writeups/1__eSjuX2MT50ZNoJ9uAGM8SA.png)

Root flag!

![](/assets/images/CTF-Writeups/1__iqyDXzVy78SfxVm6V3Ezeg.png)

See you in the next solutions!