---
title: Wonderland — TryHackMe CTF Writeup

date: '2023-12-06T18:45:33.615Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__GXcKkFsyR5YnXebyARPy3w.png
  teaser: /assets/images/CTF-Writeups/1__GXcKkFsyR5YnXebyARPy3w.png
---

Hi everyone,

In this write-up, I present the solution for the TryHackMe room called Wonderland. Link of the room is:

[**TryHackMe | Wonderland**  
_Fall down the rabbit hole and enter wonderland._tryhackme.com](https://tryhackme.com/room/wonderland "https://tryhackme.com/room/wonderland")[](https://tryhackme.com/room/wonderland)


#### Alice

We start with an initial Nmap scan:

![](/assets/images/CTF-Writeups/1__6CJq__W9PD8ymV1K57U__ZOQ.png)

According to the scan results, ports 22 (SSH) and 80 (HTTP) are open. Let’s take a look at the website.

![](/assets/images/CTF-Writeups/1__oxcO6__AaN9Dtbeuk389tcg.png)

There is no information found on the website or in the page source. We can perform a directory search on the website using Gobuster. The /img and /r directories stand out in the results. Let’s examine them one by one.

![](/assets/images/CTF-Writeups/1__LTMFpUSUnad4zHjke85L0w.png)

There are three images in the /img directory. Data may be hidden in these images. Let’s download and examine the images.

![](/assets/images/CTF-Writeups/1__k0SF2CPzMRGGQbJn9j7Ljg.png)

When we use the Steghide tool to inspect the images, we see that only “white\_rabbit\_1.jpg” contains hidden data. The message is “follow the r a b b i t.”

![](/assets/images/CTF-Writeups/1__B5tud0azxY9sKvYKmHFfOA.png)

Since we couldn’t find any other information, we can check the other directory.

![](/assets/images/CTF-Writeups/1__HMcupkJkZKfsH5xle__onWw.png)

Here, we don’t find useful information either. However, if we pay attention, the clue we obtained, “r a b b i t,” could actually be directories. Using the Dirbuster tool confirms this inference.

![](/assets/images/CTF-Writeups/1__kuI2FIPxjfro__BQovwT8Cw.png)

Similar writings are found in other directories. When we reach the last directory, we encounter the following page.

![](/assets/images/CTF-Writeups/1__vUGDAcEzp9zt12He51Vxmw.png)

Let’s inspect the page source.

![](/assets/images/CTF-Writeups/1__mlyONazgZwQIyTeb__Ai4sQ.png)

We obtain a password for the “alice” user from here. We will use this to make an SSH connection.

![](/assets/images/CTF-Writeups/1__Zk1mFO3dKGiZvnsHLsjavw.png)

By making an SSH connection, we enter the system as the user “alice.” There are two files under Alice’s user. As expected, we do not have permission to access the “root.txt” file.

![](/assets/images/CTF-Writeups/1__S7aBd9etOzxl0evGPjALyw.png)

The other file is a Python file. Looking at its content, we see that it is a poem, and a random line is selected using the Random library.

![](/assets/images/CTF-Writeups/1__ttk9eIGf7y8X6XAsTsC__cw.png)
![](/assets/images/CTF-Writeups/1__6UXZJnZ__2NBT3YZEHI20sA.png)

Let’s continue exploring the system. We see that there are also “hatter” and “rabbit” users outside of the Alice user, but we are not allowed to access them.

![](/assets/images/CTF-Writeups/1__dtac7gMRJQQtANhfO3bTRQ.png)

We can use the “sudo -l” command to check if we run files on the system with sudo privileges. According to this, the alice user can run the python file as the rabbit user.

![](/assets/images/CTF-Writeups/1__67eYbQDnfKGr5B7ZAEWwFw.png)

This leads us to path hijacking. Python, when importing libraries, looks in specific places in a specific order. The first place it looks is the location where the script is currently running. Therefore, if we create a “random.py” content in our current location and write the script we want into it, Python will automatically import it. I create a “random.py” file in the current location and write a bash command into it.

![](/assets/images/CTF-Writeups/1__ntacRUN2__fx7rcqQloESbg.png)

When we run the Python file as the rabbit user, we gain the rabbit user’s privileges.

![](/assets/images/CTF-Writeups/1__TiBfLpe7rM3wQly8n6xlCA.png)

#### Rabbit

In the Rabbit directory, we see a file named “teaParty.” Looking at the type of the file, we learn that it is an executable file.

![](/assets/images/CTF-Writeups/1__9uSUPjQ__wpmAVu9XoOF3bQ.png)

When we run the file, it automatically kicks us out no matter what we write.

![](/assets/images/CTF-Writeups/1__U7hLJr4uMswzvrW5C__8dow.png)

Let’s look at the content of the file.

![](/assets/images/CTF-Writeups/1__LuQvyq5__nwa__0____3KzbiNg.png)

As seen at the marked location, there is a “date” information returned in the file, but date is not defined as a path. Therefore, similar to before, we create a date file and add the location of the file we created to the path information. If we check the path information, we may notice that we do not have permission to create a file anywhere in the written directories.

![](/assets/images/CTF-Writeups/1__jpgcYybTHwCs5LrQY08PQw.png)

We can find a directory where we have write permission by going up to the parent directories. As seen, we have write permission to the /tmp directory.

![](/assets/images/CTF-Writeups/1__43EkosK6mUsCeJzgE0WiyA.png)

Let’s go to the /tmp directory and create a “date” file.

![](/assets/images/CTF-Writeups/1__BCaiPcfpU6twXkm1abmXqQ.png)

We write the necessary commands to get bash into the file. Then we add the information about where we wrote the file to the path.

![](/assets/images/CTF-Writeups/1__5glmGNy3aw886grxGyeyww.png)

Now, when checking the “path” information, it will go to /tmp first. Therefore, the “date” file we wrote will be executed. Make sure the “date” file is executable. When we run the “teaParty” file, the modified “date” file will run, and we will gain the privileges of the “hatter” user.

![](/assets/images/CTF-Writeups/1__a64Irou61TweRcbGfVTlPg.png)

#### Hatter

In the Hatter user’s directory, there is a file named “password.txt” containing the password of the hatter user. We can use this password to switch to the hatter user.

![](/assets/images/CTF-Writeups/1__Ew8D9dAM7jP5YRPCo3DUCw.png)

To find the vulnerabilities needed to obtain root privileges on the system, “LinEnum” tool can be used. First, download the LinEnum tool to our machine.

![](/assets/images/CTF-Writeups/1__6EPpPBXaLrD4KGyo5mZ5Wg.png)

Then, to use the tool in Wonderland, let’s turn our machine into a server.

![](/assets/images/CTF-Writeups/1__ypBVAbTy5tasZEmZwXYkLw.png)

Run the following command on the target machine.

![](/assets/images/CTF-Writeups/1__pZJySqKHtqFF9geXg5IlLw.png)

When we examine the results, we see that perl can be executed with setuid bits. This allows us to escalate to the root user.

![](/assets/images/CTF-Writeups/1__2i__3eqSvKDL3fcqWBwkjbA.png)

By looking at the perl section in [Gtfobins](https://gtfobins.github.io/gtfobins/perl/), we can find the code we need.

![](/assets/images/CTF-Writeups/1__LxbIbSl46fSZLu1jsOnAhg.png)

Once we write the code, we switch to the root user.

![](/assets/images/CTF-Writeups/1__tPQkzqJvy4P1xTJy__TwSQA.png)

Under the /root directory, we find the user flag information.

![](/assets/images/CTF-Writeups/1__1SnkZZShKcPvVN2sVR0NBw.png)

In the Alice directory, we access the root flag information!

![](/assets/images/CTF-Writeups/1__ROSPu3qzcq__WgzeJQPDmtw.png)

See you in the next solutions!