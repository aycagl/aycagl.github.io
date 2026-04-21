---
title: LazyAdmin — TryHackMe CTF Writeup

date: '2023-10-01T16:05:40.443Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__hpTVaIhRQOSY11PsOmAm2w.jpeg
  teaser: /assets/images/CTF-Writeups/1__hpTVaIhRQOSY11PsOmAm2w.jpeg
---

Hi everyone,

In this article, I will share the solution for the TryHackMe room called LazyAdmin CTF. Enjoy reading!

[**TryHackMe | LazyAdmin**  
_Easy linux machine to practice your skills_tryhackme.com](https://tryhackme.com/room/lazyadmin "https://tryhackme.com/room/lazyadmin")[](https://tryhackme.com/room/lazyadmin)


Firstly, we start with nmap scan:

![](/assets/images/CTF-Writeups/1__Nhj8nyVBWhzv7ANugTPDQQ.jpeg)

According to the scan results, there are 2 open ports: port 22 SSH and port 80 HTTP. Let’s take a look at the web page.

![](/assets/images/CTF-Writeups/1__f____XH8aJs__o__830s3JSTLA.jpeg)

We see the default Ubuntu page. To find more information, let’s use the **gobuster** tool for further investigation.

![](/assets/images/CTF-Writeups/1__X24EFizhMWwGEnJVdYBGSA.jpeg)

According to the gobuster results, we reach a page called /content. Let’s check it out.

![](/assets/images/CTF-Writeups/1__9pXk6hAdOdW7v__jDXSbxlA.jpeg)

We encounter the SweetRice page. The page mentions that the site is currently under construction. From here, we can look for exploits for SweetRice, but first, I wanted to use the “**dirbuster**” tool to see if we can find more information.

I accessed the dirbuster interface by typing the “dirbuster” command into my terminal.

![](/assets/images/CTF-Writeups/1____iue9lvyyoVLukiM3nxTcw.jpeg)

Start dirbuster:

![](/assets/images/CTF-Writeups/1__co1aFjh6XlybcJ2K__il4Ag.jpeg)

When examining the results, two phrases caught my eye: First, the mysql backup file under /content/inc content. We can find useful data from the database. Second, the /content/as content. Let’s investigate them one by one.

When we download and inspect the SQL file, we find a lot of information.

![](/assets/images/CTF-Writeups/1__GWWpN61nbBwiZ449Jc4ZNQ.jpeg)

The “manager” name and the provided password are noteworthy. The password is likely a hashed expression. I obtain the password by cracking the hash value using [Crackstation](https://crackstation.net/).

![](/assets/images/CTF-Writeups/1__EVXje__Xgbcrvt74Hht8ElA.jpeg)

Now, let’s go to the /content/inc/ page. We don’t see anything significant.

![](/assets/images/CTF-Writeups/1__nwNcq__PE8nof5GpA6jd6kA.jpeg)

Next, let’s go to the /content/as page, and voila! We find a login screen!

![](/assets/images/CTF-Writeups/1__lKnWtYTkVUP0VRTSAFXxJQ.jpeg)

We can use “manager” and the password we cracked to log into the system. Let’s explore the system a bit.

![](/assets/images/CTF-Writeups/1__isTV9nDPWSk3j0LExxkDNg.jpeg)

We notice places where we can upload files. The first thing that comes to mind is to infiltrate the system using a reverse shell. When we look at the “**Data Import**” section, we can see that we can upload a reverse shell here. I used the site in the link below for the reverse shell:

[**php-reverse-shell/php-reverse-shell.php at master · pentestmonkey/php-reverse-shell**  
_Contribute to pentestmonkey/php-reverse-shell development by creating an account on GitHub._github.com](https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php "https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php")[](https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php)

Since PHP is used on the web page, I used a PHP reverse shell. I entered my machine’s IP address into the $ip part.

![](/assets/images/CTF-Writeups/1__n8a0t5zfopbSVvBTHGBdCw.jpeg)

I uploaded the file to /content/inc/mysql\_backup/ . (When uploading the file to the system, I used the _.php5_ extension because sometimes systems may not allow .php extensions.)

![](/assets/images/CTF-Writeups/1__tnvENOAuuDOhYKvZH4NERg.jpeg)

When I go to /content/inc/mysql\_backup/ after uploading the file, I see that my reverse shell file is there.

![](/assets/images/CTF-Writeups/1____BKdFuhSqcqHolJpxDrUvw.jpeg)

Now, let’s open the netcat listener in our terminal.

![](/assets/images/CTF-Writeups/1__pbr4KnOTBALkl__Idy__g8Ug.jpeg)

When we click on our reverse shell file from the web page, we see that we have entered the system. _Important note: Do not close the web page until you exit the system._

![](/assets/images/CTF-Writeups/1__FoZaAJOLGMG1hjaH8gNBgw.jpeg)

We obtained our first flag “user.txt” on the system!

![](/assets/images/CTF-Writeups/1__RrGhzh__V5WpSkyMp71oSXw.jpeg)

Now it’s time for privilege escalation! I check if there is a file that I can run with sudo privileges on the system using the “_sudo -l_” command.

![](/assets/images/CTF-Writeups/1__H__8__lob__fDF1vZC7lJJoVA.jpeg)

It seems we can run the backup.pl file with sudo privileges. When we look inside the file using the “cat” command, we can see that it runs the “/etc/copy.sh” file. Let’s check the content of this file.

![](/assets/images/CTF-Writeups/1__IfWdUuARhKSXKKR40VbgrQ.jpeg)

Inside /etc/copy.sh, we see that a netcat reverse shell listener is running. We can also verify this from the [Pentestmonkey](https://pentestmonkey.net/cheat-sheet/shells/reverse-shell-cheat-sheet) site.

![](/assets/images/CTF-Writeups/1__KRQGK3sZzq0uLQ__QaluD2w.jpeg)

By writing our own IP address and port values, we rewrite the /etc/copy.sh file. Then, we run it as instructed with the _sudo_ command.

![](/assets/images/CTF-Writeups/1__ds__vCgv3VH9p__l8xIGRp1w.jpeg)

By opening a netcat listener on the port we specified in our terminal, we infiltrate the system as root.

![](/assets/images/CTF-Writeups/1__zOMcyH5LP2L2ZPwq2GCA6g.jpeg)

We find the flag information by locating the “root.txt” file!

![](/assets/images/CTF-Writeups/1__vqgR__z__rI__fxd3mp2NuAkQ.jpeg)

Thank you for reading. See you in the next solutions!