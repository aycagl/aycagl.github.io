---
title: Mr. Robot - TryHackMe CTF Writeup

date: '2023-11-02T21:08:32.424Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__WrwdcBfUDun9PNEHT9F53g.png
  teaser: /assets/images/CTF-Writeups/1__WrwdcBfUDun9PNEHT9F53g.png
---

Hi everyone,

In this article, I am presenting the solution for the TryHackMe room “Mr. Robot.” Enjoy your reading! Room link:

[**TryHackMe | Mr Robot CTF**  
_Based on the Mr. Robot show, can you root this box?_tryhackme.com](https://tryhackme.com/room/mrrobot "https://tryhackme.com/room/mrrobot")[](https://tryhackme.com/room/mrrobot)


#### Key 1:

We begin with an initial nmap scan. Here, we use the -sV parameter to retrieve version information, -sC parameter to obtain script details, and -T4 parameter for faster scanning.

![](/assets/images/CTF-Writeups/1____3EnGw3tMX4yD843Evizhw.png)

Based on the scan results, we discover 3 ports. Port 22 for SSH is closed, while ports 80 and 443 are open. Let’s examine the website.

![](/assets/images/CTF-Writeups/1__OkBs5EV66Zauk__KnTGvRBg.png)

When we visit the website, we encounter some text and commands we can use. Running these commands, we find videos and other content but nothing particularly useful. To discover subdirectories, let’s use the gobuster tool.

![](/assets/images/CTF-Writeups/1__cEDG9mPXaWYxKBcuoRrA8w.png)
![](/assets/images/CTF-Writeups/1__FXA4KfiKhCwKCpLjRvajsw.png)

The gobuster results reveal many subdirectories, but most of them do not contain valuable information. Let’s navigate to the /readme subdirectory.

![](/assets/images/CTF-Writeups/1__uKNrQO5__e__rX6lk5__70rGA.png)

Even here, we don’t find any useful information. Let’s proceed to the /robots.txt subdirectory.

![](/assets/images/CTF-Writeups/1__pzxus9NnKh3ZwbsIzrq13w.png)

Here, we find the first key and a dictionary. Let’s start by obtaining the key.

![](/assets/images/CTF-Writeups/1__e8SdkQl2ofUMcSMTz71Emw.png)

#### Key 2

By using the command “/fsocity.dic,” we download the dictionary file to our machine, which we’ll use shortly.

![](/assets/images/CTF-Writeups/1__yc__TVdfs74TDlK4pxn2EKA.png)

When we go to the /wp-login directory that came from the Gobuster results, we encounter the WordPress login screen. We can log in using the dictionary information we obtained.

![](/assets/images/CTF-Writeups/1__yRZAkvxRN8og8Y__gQKZn8g.png)

When we explore the dictionary, we notice some repeated words, which might slow down our search. We can use the “wc” command to check the total line count and use “sort -u” to remove duplicates, saving the output to a file named mrrobot.

![](/assets/images/CTF-Writeups/1__upCvErvOHwhq__HyP7TgDsw.png)

When attempting random logins on the login screen, we receive an “Invalid username” error. This error message can be a security vulnerability that we can exploit using the BurpSuite tool. Our goal is to capture traffic while making login attempts and try to crack the password using the information it contains.

![](/assets/images/CTF-Writeups/1__EsJ__rToGG8w8NiNFOSaU9Q.png)

First, let’s open the BurpSuite tool. I’m using the FoxyProxy extension to capture traffic from my browser in BurpSuite. You can use FoxyProxy for both Chrome and Firefox. Once FoxyProxy is activated, I turn on “intercept” in the BurpSuite tool.

![](/assets/images/CTF-Writeups/1__GmhRwXu__EBrGiwwXv25__VA.png)

By attempting a random username (admin) and password (admin) on the login screen, we capture the traffic with BurpSuite. The line indicated in Figure 15 is relevant to this. We copy this information.

![](/assets/images/CTF-Writeups/1__pROMjCn92ol5dkZ6Jc9QBw.png)

Now, let’s use the Hydra tool to perform password cracking. The following command will help:

![](/assets/images/CTF-Writeups/1__Kzp6FoEtZ4kMl3j1pnca7g.png)

In the first step, we need to obtain the username. We use -L for the username list and -p for a random password. Since we are using the Hydra tool with the http-post-form module, we specify this. We enclose the page we want to attempt, which is /wp-login.php, and the copied part from the BurpSuite tool in double quotes. We update the user field as ^USER^, and at the end, we specify the error we received, “Invalid username,” and run the command.

We have obtained the username!

![](/assets/images/CTF-Writeups/1__WhWDzh226lZVPn__lwhST4Q.png)

When we enter the username, we encounter a different error related to the password. This time, we will use the Hydra tool to find the password.

![](/assets/images/CTF-Writeups/1__3u8QcFr9dMTyk6PBl3yQnw.png)

Since we now know the username, we use the -l parameter for the username and -P parameter for the mrrobot file as the password list. We specify ^PASS^ for the password field, Elliot for the log field, and the last part, “The password…,” for the error we received. Running the command, we obtain the password.

![](/assets/images/CTF-Writeups/1__T6Yx3yxEeypwTFWT2PLldg.png)

With the obtained information, we log into the system. Upon exploring the system, we discover that we can make edits in the “Editor” section under “Appearance.” Here, we can replace the relevant code with our own code to obtain a reverse shell.

![](/assets/images/CTF-Writeups/1__81fx__wUA089P85mMVUl__hQ.png)
![](/assets/images/CTF-Writeups/1__HU8v__R3ZkXEYU__LFKS3__7A.png)

Let’s use the [pentestmonkey](https://github.com/pentestmonkey/php-reverse-shell/blob/master/php-reverse-shell.php) code for this.

![](/assets/images/CTF-Writeups/1__SisB2C0S__3gJnv5as6nACg.png)

In the pentestmonkey code, we replace $ip with our local IP address. We can leave the port section as is. We prefer to upload the code to the “archive.php” page, but it can also be uploaded to the “404.php” section. After making the necessary changes, we save the code.

![](/assets/images/CTF-Writeups/1__QBX0JnU8tWwZ4__5NF33Y8g.png)

Next, we open a netcat listener in our terminal. By visiting [http://10.10.234.108/wp-content/themes/twentyfifteen/archive.php](http://10.10.234.108/wp-content/themes/twentyfifteen/archive.php), we execute the reverse shell code and gain access to the system. (Here, the IP part is the machine’s IP address.)

![](/assets/images/CTF-Writeups/1__ez22T6Uc3nXjqhjgNzRaXw.png)

We have logged into the system as the daemon user. Under the /home directory, we see that there are 2 files for the robot user.

![](/assets/images/CTF-Writeups/1__sMUKWA3Wj9ZzgsjOUtW85w.png)

We cannot open the file containing the second key. We need to switch to the robot user.

![](/assets/images/CTF-Writeups/1__47SasML0gVVNKbFWEIO__dA.png)

Inside the “password.raw-md5” file, we find the MD5 encrypted password for the robot user. Let’s crack it using [Crackstation](https://crackstation.net/).

![](/assets/images/CTF-Writeups/1__K__6bZvIKh3u__k0BQgeIuHA.png)

We have obtained the password for the robot user. When we attempt to switch users, we encounter an error since we are not in the terminal.

![](/assets/images/CTF-Writeups/1__ZOmXLz30WB2XQZElYJsp4w.png)

We need to transition from the shell to the terminal. To do this, we use the Python command found on the [ropnop blog](https://blog.ropnop.com/upgrading-simple-shells-to-fully-interactive-ttys/).

![](/assets/images/CTF-Writeups/1__iTLgzlr9XzVtOjVWWS0W1w.png)

Finally, we switch to the robot user and obtain the second key!

![](/assets/images/CTF-Writeups/1__u8loXju55CAywrgoaHQ__zw.png)

#### Key 3:

We are in the process of elevating privileges for the last key. I check if I can run a file with sudo privileges using “sudo -l,” but I find that I can’t.

![](/assets/images/CTF-Writeups/1__cCU__Iw8FTouemeIm7sOEeA.png)

We can find SUID files to escalate to the root user. To find SUID files, we use the relevant command in the terminal. (The “2>/dev/null” part is used to avoid error messages.)

![](/assets/images/CTF-Writeups/1__Ef2GPJbAbhXAr2eFQ3ZDcg.png)

When we examine the SUID files we found on the [Gtfobins](https://gtfobins.github.io/gtfobins/nmap/) page, we realize that we can use nmap to our advantage.

![](/assets/images/CTF-Writeups/1__DceDsxJyqxCmKR__NnLWExQ.png)

With the nmap SUID file, we can run the nmap tool with root privileges. We transition to the nmap interface by typing “nmap — interactive” in our terminal. Using the “!sh” command, we obtain a shell. And ultimately, we have root access!

![](/assets/images/CTF-Writeups/1__Zy1lCTgX1AMxHE79WdMywA.png)

Under the /root directory, we find our third key!

![](/assets/images/CTF-Writeups/1__7FkgGXI6__4CHIaWtsjMBhQ.png)

Thank you for reading. See you in the next solutions!