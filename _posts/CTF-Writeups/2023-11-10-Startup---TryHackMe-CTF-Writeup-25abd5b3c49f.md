---
title: Startup — TryHackMe CTF Writeup

date: '2023-11-10T17:41:31.084Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__sTMYdygjbb2d9__Pj4y2QmQ.png
  teaser: /assets/images/CTF-Writeups/1__sTMYdygjbb2d9__Pj4y2QmQ.png
---

Hi everyone,

In this article, I present the solution to the TryHackMe room named Startup. I hope you enjoy reading! The link to the room:

[**TryHackMe | Startup**  
_Abuse traditional vulnerabilities via untraditional means._tryhackme.com](https://tryhackme.com/room/startup "https://tryhackme.com/room/startup")[](https://tryhackme.com/room/startup)


#### Secret spicy soup recipe

Firstly, we start with an nmap scan. According to the scan results, 3 ports are open: 21 ftp, 22 ssh, and 80 http. We see that anonymous login is allowed on the ftp port. Let’s start by accessing the ftp port.

![](/assets/images/CTF-Writeups/1__o__lZlIB3E7vlvGFBm1sp1A.png)

We log in with the username ‘anonymous’ and leave the password blank. Inside, we see a picture and a txt file. Let’s use the ‘_get_’ command to download them to our system.

![](/assets/images/CTF-Writeups/1____VRjFf__bDJRRdugDH9r0Wg.png)

We don’t find any useful information in “notice.txt”. Similarly, we don’t get any results from the picture.

![](/assets/images/CTF-Writeups/1__aEaNXUvBXQGWxakQDBZHHw.png)
![](/assets/images/CTF-Writeups/1__NqbYmkg9WkWnw1QkkynbSg.png)

When we visit the web page, we see that it is still in the development stage.

![](/assets/images/CTF-Writeups/1__aR1QgBIBAVLJGnHi7cVVcg.png)

Let’s use gobuster to search for subdirectories.

![](/assets/images/CTF-Writeups/1__FtPsVaF56NypWz4YCJmduw.png)

We find a subdirectory named ‘/files’. When we go there, we see the same information we obtained from the ftp login.

![](/assets/images/CTF-Writeups/1__FOsS49Ml6T5Nj694ag32CQ.png)

So, let’s reconnect to ftp and upload a reverse shell to the system. To do this, I modify the IP part of the code found on the [pentestmonkey github page](https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php) with my own IP and save it.

![](/assets/images/CTF-Writeups/1__WIaTD0z5__D9rN____quFqbtA.png)

Then, I reconnect to ftp and upload my file to the ‘/files/ftp’ directory using the “_put <reverse shell file>_” command.

![](/assets/images/CTF-Writeups/1__nl__tFHonVn1JVBsA0__8VzA.png)

We can see that the uploaded file is under /files/ftp.

![](/assets/images/CTF-Writeups/1__09T2hBLmct__6txdhj20eyQ.png)

Before running the file, I open a netcat listener on my terminal. Then I click on the file and enter.

![](/assets/images/CTF-Writeups/1__JQ4DdtF1UHeJpBcQHvwsfg.png)

To achieve a stable terminal, I enter the python command into the system. You can find this command [here](https://blog.ropnop.com/upgrading-simple-shells-to-fully-interactive-ttys/).

![](/assets/images/CTF-Writeups/1__JN75NQw__4rrrHMBDIclfUQ.png)

Then, with the ‘_ls_’ command, I see a file named “recipe.txt”. When I enter it, I reach our first flag.

![](/assets/images/CTF-Writeups/1__4nP1rmSgaWESrSpelG38Cg.png)

#### user.txt

Next, I enter another interesting directory, ‘/incidents’. There is a pcapng file here.

![](/assets/images/CTF-Writeups/1__4sUIMi7ldPO2EcTvp8F__2w.png)

We can examine the file using the Wireshark tool. First, we need to copy the file to our system with the following command.

![](/assets/images/CTF-Writeups/1__jADY0XVpC8ZkilHEviULDw.png)

Then, by clicking on the file, we can download it.

![](/assets/images/CTF-Writeups/1__W2tepRM67WD03EaHHmcd__A.png)

Let’s open the file with Wireshark. By typing “data” into the filtering section above, I make it easier for the tool to find the data. By right-clicking on the TCP protocol, I select _Follow -> TCP Stream_ to view the content.

![](/assets/images/CTF-Writeups/1__uum__3kF18U2t0YdLpaNuUg.png)

We can see behaviors similar to what we did on the system. We find a password downwards. We will use this password to switch to the Lennie user on the system.

![](/assets/images/CTF-Writeups/1__PBcdHA5YoMJNaGvtH4GZ__Q.png)
![](/assets/images/CTF-Writeups/1__a8__JHketn68l1plqn5JkAQ.png)

Again, using reverse shell, we become the Lennie user. From here, let’s go to the /home/lennie directory and obtain the “user.txt” flag.

![](/assets/images/CTF-Writeups/1__dG__zAuOMSv__HE2WX7mOWJw.png)

#### root.txt

Now it’s time for the root stage! First, let’s examine the Documents section under the lennie user. There are three txt files here. When we look at their contents, we don’t get any useful information.

![](/assets/images/CTF-Writeups/1__ENf7pxZGI7URcn0__Gbyi3w.png)

Now let’s look at the scripts section. Here, there is a txt file and a bash script. Both are owned by the root user.

![](/assets/images/CTF-Writeups/1__if1qjduSGLBYVEihaq__dVA.png)

The content of the txt file is empty, but there is a script in planner.sh. It assigns the content of the txt file to a LIST variable, then calls another script file.

![](/assets/images/CTF-Writeups/1__eczZnyklZTgh9nVhgvZwpA.png)

Let’s look at the other script, print.sh.

![](/assets/images/CTF-Writeups/1__uahBPpymIsNSoajplCXFMg.png)

This script simply makes the “Done!” message appear on the screen. The owner of this file is the lennie user, but the root user indirectly runs this file. So, by adding another reverse shell to this file, we can elevate to the root user.

Note that the “startup\_list.txt” file is updated every minute. Therefore, when we add our reverse shell code, the file will run every minute, allowing us to achieve our goal within a minute.

![](/assets/images/CTF-Writeups/1____TTLApKRdaBMHiWN7bZ0lA.png)

By changing the IP and port information of the bash code found on the [pentestmonkey](https://pentestmonkey.net/cheat-sheet/shells/reverse-shell-cheat-sheet) site according to our own, we write it into the file.

![](/assets/images/CTF-Writeups/1____bZOCQrgJ4ApRzzeyfyIkA.png)
![](/assets/images/CTF-Writeups/1__SGFC6vI__B7sTrzHrkzzLIg.png)

Then, we open a netcat listener on our terminal. After a minute, when the file is updated, we log into the system with root privileges.

![](/assets/images/CTF-Writeups/1__rNpxp6CDTa3plmQtjbTSmA.png)

And root flag!!!

![](/assets/images/CTF-Writeups/1__AFK0vzFS03ntGFolmKg9IQ.png)

Thank you for reading. See you in the next solutions!