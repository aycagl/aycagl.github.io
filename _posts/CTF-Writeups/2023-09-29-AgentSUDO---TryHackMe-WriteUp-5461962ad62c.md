---
title: AgentSUDO — TryHackMe WriteUp
date: '2023-09-29T14:44:15.367Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - TryHackMe
header:
  # image: /assets/images/CTF-Writeups/1__C97LOSmPy__cRSFeI3aBScg.jpeg
  teaser: /assets/images/CTF-Writeups/1__C97LOSmPy__cRSFeI3aBScg.jpeg
---

Hi everyone,

In this article, I am sharing the solution for the TryHackMe room called AgentSUDO. Enjoy reading!

[**TryHackMe | Agent Sudo**  
_You found a secret server located under the deep sea. Your task is to hack inside the server and reveal the truth._tryhackme.com](https://tryhackme.com/room/agentsudoctf "https://tryhackme.com/room/agentsudoctf")[](https://tryhackme.com/room/agentsudoctf)


We begin with nmap scan as the first step.

![](/assets/images/CTF-Writeups/1__kIJODUZ8yY11jRtllMFoKQ.jpeg)

According to the scan results, there are **_3_** open ports: ftp, ssh, and http.

Let’s start by visiting the website:

![](/assets/images/CTF-Writeups/1__Ed5MzSxOpvEDg2yclbINvQ.jpeg)

We are presented with a message that says we need to enter a codename in the “**_user-agent_**” format to access the site. This information is from an agent named Agent R. We cannot find any other information here.

We can further inspect the website using the “**burpsuite**” tool or the “**curl**” command. I chose to use the curl command. The curl command is a command used for various purposes, such as checking URLs and transferring data on web pages. Let’s look at the URL information sent by the person named “Agent R.”

![](/assets/images/CTF-Writeups/1__44m54VSV3O2cXQ0VfxEc1w.jpeg)

In the text that appears, we are asked if we are one of the 25 employees. From here, we can deduce that we need to derive clues from the letters of the alphabet. Let’s try the letters one by one.

![](/assets/images/CTF-Writeups/1__apkpjQCVtuPcIAMn4RSybQ.jpeg)
![](/assets/images/CTF-Writeups/1__sI__B69JF7__5tC__r9ZFJ1mA.jpeg)
![](/assets/images/CTF-Writeups/1__u2IsYXGoQHWcPnedI4snpA.jpeg)

We got a result starting with the letter “C”! We reach a message sent to an agent named **_Chris_**. It is mentioned that Chris’s password is weak. Let’s try to crack Chris’s password using the **Hydra** tool.

![](/assets/images/CTF-Writeups/1__5X08lorPoSgGJpHki4gugA.jpeg)

We obtain the FTP password for Chris. Let’s establish FTP connection.

![](/assets/images/CTF-Writeups/1__JDBZJunme__hx__awGjqexXg.jpeg)
![](/assets/images/CTF-Writeups/1__F91OE7ZSTj__P6oHPPgi9Gw.jpeg)

Here, we encounter three files. Let’s fetch the content of the text file and see what it contains.

![](/assets/images/CTF-Writeups/1__r5V__HK__pqZgrtxnyhmHFnw.jpeg)

Hmm… Here, we see that there is a message from Agent C to Agent J. It mentions that Agent J’s password can be found in one of the pictures. Let’s retrieve the images from FTP.

![](/assets/images/CTF-Writeups/1__h3QGushrj1OYPmNsfnn7ZQ.jpeg)

We can examine the images using the “**binwalk**” tool. Binwalk is a tool that examines images for embedded files.

![](/assets/images/CTF-Writeups/1__18hTb0IQcLRlMAHDl6Uo6w.jpeg)

In the end, we can find information about an embedded zip file. We extract the zip file using the “binwalk” tool with the “-e” parameter.

![](/assets/images/CTF-Writeups/1__lmT7fH3g50__pG1GwzkhAcg.jpeg)

We can crack the password of the extracted zip file using the “**john**” tool.

![](/assets/images/CTF-Writeups/1__imvN1qhnFTgRVdgmrbkF3A.jpeg)

First, we need to convert the zip file into a format that “john” can use. We can use “**zip2john**” for this purpose. Then, when we crack the password with “john,” we obtain the information that it is “**_alien_**.”

![](/assets/images/CTF-Writeups/1__ysKLO94RiYDYYd__klMDsWQ.jpeg)

After obtaining the password for our zip file, we use the following command to read the file:

_7z e 8702.zip_

![](/assets/images/CTF-Writeups/1__gsoVtXuhNtn03U2Dyw__QGA.jpeg)

Now we can read the “To\_agentR.txt” file.

![](/assets/images/CTF-Writeups/1__ugO0DyEc5G__UFAEmHPjHRg.jpeg)

Inside the message, there appears to be a scrambled expression. It looks like an encoded expression. Let’s decode it using the following page:

[**Base64 Decode and Encode - Online**  
_Decode from Base64 format or encode into it with various advanced options. Our site has an easy to use online tool to…_www.base64decode.org](https://www.base64decode.org/ "https://www.base64decode.org/")[](https://www.base64decode.org/)

![](/assets/images/CTF-Writeups/1__Nhyy__Krx4p3cn6Rmqqk0Ww.jpeg)

**_Area51_**! So, what is this password for? There was one last image we didn’t look at. Let’s extract the image using the “**steghide**” tool and enter the password we found.

![](/assets/images/CTF-Writeups/1__XghCnFycwEWYarELvhftIA.jpeg)

In the image’s message, we find “**_james_**” agent’s password. Let’s enter the system as the “james” user via an SSH connection.

![](/assets/images/CTF-Writeups/1__TLBLFdpO2p1XhQzRrylRaA.jpeg)

As a result, we reached the first flag information from the “user.txt” file. There is also an image in the system. Let’s use the “**scp**” command to transfer the image to our own system. Then, let’s do a Google search.

![](/assets/images/CTF-Writeups/1__Dsm2Ayrpz4N10VQVx8gV4w.jpeg)

We find out that the image is the “**_Roswell alien autopsy_**”.

![](/assets/images/CTF-Writeups/1__Gn5g0__Wcqe__KOEkS5HG0lg.jpeg)

Let’s establish our SSH connection again. We check if there is a file we can run with sudo privileges on the system using the “**sudo -l**” command.

![](/assets/images/CTF-Writeups/1__UD58rYFo3TowomY3Fh4Vjw.jpeg)

We come across interesting information like _(ALL, !root) /bin/bash_. Let’s search on Google.

![](/assets/images/CTF-Writeups/1__mnu51JVDTOFWhF__1YdkMgA.jpeg)
![](/assets/images/CTF-Writeups/1__vVn2yRYkRX0Oc__SZDauyZQ.jpeg)

We find an exploit related to this on **Exploit DB**. When we run the code mentioned in the exploit on the system, we see that we escalate to the root user.

![](/assets/images/CTF-Writeups/1__0VVIci5dnoe__LMwlEfOZcg.jpeg)

Finally, we also read the “root.txt” file, and there you have it! We also discover that the “**_DesKel_**” user is the same as Agent R!

Thank you for reading. See you in other solutions!