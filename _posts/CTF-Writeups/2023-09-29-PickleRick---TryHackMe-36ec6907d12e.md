---
title: PickleRick — TryHackMe

date: '2023-09-29T14:41:42.915Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__hZII4ad9X__5c2__ys5fsOKw.jpeg
  teaser: /assets/images/CTF-Writeups/1__hZII4ad9X__5c2__ys5fsOKw.jpeg
---

Hi everyone!

In this write-up, I’m sharing the solution for the TryHackMe room called PickleRick. Room link:

[**TryHackMe | Pickle Rick**  
_A Rick and Morty CTF. Help turn Rick back into a human!_tryhackme.com](https://tryhackme.com/room/picklerick "https://tryhackme.com/room/picklerick")[](https://tryhackme.com/room/picklerick)


First, we start with nmap scan.

![](/assets/images/CTF-Writeups/1__tP5f31mp__FDk__uI__abgMjQ.jpeg)

From the scan results, we see that ports 22 (SSH) and 80 (HTTP) are open. Let’s take a look at the web page.

![](/assets/images/CTF-Writeups/1__KQJvEjTA__DR2UPp9SRhpNA.jpeg)

On the page that appears, we see that Rick is asking for help from Morty. Let’s right-click and view the page source.

![](/assets/images/CTF-Writeups/1__l51sI2N0GdiPTpywVzSwhQ.jpeg)

Interesting! We’ve got a username. Let’s make a note of that. To conduct further investigation, let’s use Gobuster.

![](/assets/images/CTF-Writeups/1__lbxbFXPrniTZoOBuR0Dtlg.jpeg)

Based on Gobuster scan results, we find directory information for /assets and /robots.txt. Let’s check them one by one.

![](/assets/images/CTF-Writeups/1__fWl__qHFWqWsmPo__lpnbvKQ.jpeg)

In the /assets directory, we see images along with page code. We didn’t find much useful information there. Let’s check the /robots.txt file.

![](/assets/images/CTF-Writeups/1__ac8UVlmfbxZyu5NeqPVR0A.jpeg)

Here, we encounter some meaningless text. Could it be a password? Now, where can we use the username and password we obtained? The results from Gobuster weren’t sufficient. Let’s use Dirbuster.

You can access Dirbuster by typing “dirbuster” in your terminal.

![](/assets/images/CTF-Writeups/1__BqX0RKu5CpobwlMjG7gbKQ.jpeg)

With Dirbuster, our goal is to find directories with different extensions. I want it to primarily search for php and txt extensions, and after making the necessary settings, I click the start button.

![](/assets/images/CTF-Writeups/1__dv3hU1CNNIEUnrVuyllOTw.jpeg)
![](/assets/images/CTF-Writeups/1__yQ49qHlTpJSWvpSLcoRW2g.jpeg)

In the end, it reveals a directory named “login.php.” Let’s see what’s inside!

![](/assets/images/CTF-Writeups/1__Ct__UGliAo30Zdq1MjOL9fA.jpeg)

Let’s enter the username and password we found. Ultimately, we managed to get inside.

![](/assets/images/CTF-Writeups/1__qlzcZ6NWkqLpapXg4NCBbQ.jpeg)

We are presented with a command panel. We don’t have access to other places. We can operate within the command panel as if it were our own terminal. Let’s see what’s there with the “ls” command.

![](/assets/images/CTF-Writeups/1__VA6iwt17udq8X8KL95sZNg.jpeg)

Here, we find the “clue.txt” file and the “Sup3rS3cretPickl3Ingred.txt” file, our first flag! When we try to read the file with the “cat” command, it denies permission.

![](/assets/images/CTF-Writeups/1__DQ2PXQKVM8OLLPt__tk6f2Q.jpeg)

Let’s look for alternative commands to the “cat” command online. After a bit of research, we find that we can use the “less” command as an allowed command.

Ta daa! The first flag!

![](/assets/images/CTF-Writeups/1__frdHrqv43X225OxbkmmesA.jpeg)

Now, let’s look into the “clue.txt” file.

![](/assets/images/CTF-Writeups/1__CAcYMgUt6xt__AeoJ24q3Hg.jpeg)

It asks us to check the file system for the other ingredients. Since we don’t know how many directories there are, we use the “ls” command multiple times to go up a few directories.

![](/assets/images/CTF-Writeups/1__vEwDXjIVNvghifr6AxFNtw.jpeg)

Let’s go into the home directory and see what’s inside.

![](/assets/images/CTF-Writeups/1____Yz7gsGhjJrChR2cPccD0w.jpeg)

When we enter the “rick” directory, we find the second ingredient.

![](/assets/images/CTF-Writeups/1__Szf__e8A2Fn5vMievh1vLjQ.jpeg)
![](/assets/images/CTF-Writeups/1__6pIO0P__SCumpW__VvqVKeRg.jpeg)

Now it’s time to find the third ingredient, which we suspect is in the root directory. Let’s use the “sudo -l” command to see which files we can execute with sudo privileges.

![](/assets/images/CTF-Writeups/1__kmXynvYX0jCnmJuDNgL8sA.jpeg)

In the end, we see that we can execute files with sudo privileges without a password. Fantastic! All we need to do is add “sudo” before our command.

![](/assets/images/CTF-Writeups/1____jKm__LEDdehnI4zAmbJq7w.jpeg)

Final flag!

![](/assets/images/CTF-Writeups/1__PBx3s3q9tl7T5izX0kMimQ.jpeg)

See you in other solutions!