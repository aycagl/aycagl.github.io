---
title: HTB — Agile Writeup

date: '2026-01-12T18:40:22.795Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - HackTheBox
header:
  # image: /assets/images/CTF-Writeups/1__HKFeUPphJXI7FP9ZXf8__kA.png
  teaser: /assets/images/CTF-Writeups/1__HKFeUPphJXI7FP9ZXf8__kA.png
---

Hello everyone! In this post, I will explain the walkthrough of the HackTheBox Agile machine (Medium level, Linux).  
I hope you enjoy reading.


First, we start by running Nmap scan. According to the scan results, two ports are open: **22 (SSH)** and **80 (HTTP)**. Since there is no anonymous access on the SSH service, let’s continue from the web application on port 80.

![](/assets/images/CTF-Writeups/1__GjEdF33ao9yGb__7427znJw.jpeg)

To access the website, we add the IP address to our **/etc/hosts** file. When we open the website, we reach a Password Manager web page.

![](/assets/images/CTF-Writeups/1__N8WZqdI853HjcOAzcm97XQ.jpeg)

After investigate the page a bit, we encounter an error screen.

![](/assets/images/CTF-Writeups/1__b2LNHaKpHPv9MmBtDiATRw.jpeg)

At the bottom of the error page, we can see that this is a **Flask Werkzeug debugging page**. With this debugging page, it is possible to access a console directly from the page. However, as in newer versions of Werkzeug, a PIN is required to access the console.

![](/assets/images/CTF-Writeups/1__QPFv223KAHtZXA346AEvtQ.jpeg)
![](/assets/images/CTF-Writeups/1__TUd8YCOd11JY__XbpJuj8Jg.jpeg)

Let’s keep this debugging page in mind and continue.

By registering with a random username, we can access the vault page and see that we can generate passwords for any site.

![](/assets/images/CTF-Writeups/1__iraQmeEYH4uTSB42eylbvQ.jpeg)

On the vault screen, when we click the **“**Export**”** button, we can see that it downloads a file with a filename generated specifically for us. When we inspect the requests in Burp, we notice that the download is performed via a GET request.

![](/assets/images/CTF-Writeups/1__AdmEQuDXSjApm7L3Xt__cWw.jpeg)

Fetching the file directly by name via a GET request suggests a potential **Arbitrary File Read** vulnerability. When we try to traverse to parent directories and read /etc/passwd, we confirm that the file read vulnerability is indeed present.

![](/assets/images/CTF-Writeups/1__XZykhlEcF1P7UrLJ06pN3Q.jpeg)

At this point, after doing some research online based on our findings, we can find a payload that generates the Werkzeug debug PIN using the debugging page we discovered earlier (the relevant payload can be found on [**HackTricks**](https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-web/werkzeug.html)). For the payload to work, we need values for the public bits and private bits, which we can retrieve from the target by abusing the file read vulnerability.

![](/assets/images/CTF-Writeups/1__3__vUwSVEQgipYFzNC0AnvQ.jpeg)

Let’s start with probably\_public\_bits. To obtain the username from the system, it is enough to check /proc/self/environ.

![](/assets/images/CTF-Writeups/1__wPFw0qW4v__TJw46J4V__eiQ.jpeg)

We can obtain the modname and attribute name fields from the debugging page.

![](/assets/images/CTF-Writeups/1__rVzbPBOJjQel2ZkGqn7Nvw.jpeg)

For private\_bits, first we need the machine’s MAC address. From /proc/net/arp, we learn the network interface name. Then we can retrieve the MAC address from /sys/class/net/<device id>/address.

![](/assets/images/CTF-Writeups/1__Fv8JTynyl3mCevWGrCBfjA.jpeg)
![](/assets/images/CTF-Writeups/1__OHrtK3XQCaTaqmd2NJo3Ew.jpeg)

We convert this MAC address to decimal using Python’s “print” and obtain the first part of the private\_bits section.

For the second part, we take the machine-id from /etc/machine-id and append to it the value we read from /proc/self/cgroup.

![](/assets/images/CTF-Writeups/1__O0g7WcEP1GExfJrhacXvyQ.jpeg)
![](/assets/images/CTF-Writeups/1__pvA3YAXf63pvOOo6yYvLJA.jpeg)

After placing the discovered values into the script and running it, we obtain the PIN. When we enter this PIN by clicking on any console element in the debugging page, we can see that the console opens.

Then, start a netcat listener on the host system and write a bash reverse shell payload into the opened console area.

![](/assets/images/CTF-Writeups/1__Pifpytuy1pTfX7POB4ybgg.jpeg)

We can see that a shell lands on our netcat listener.

![](/assets/images/CTF-Writeups/1__apb__ZSJTpwogJiZV3RYEsw.jpeg)

When we explore the system, we notice that there are three users under /home, but we do not have permission to read any of their home directories. Similarly, we do not have sudo privileges at this stage.

![](/assets/images/CTF-Writeups/1__H9__M__7nVToQGkg56rUrY2A.jpeg)

After digging a bit more, we find a file named config\_prod.json under the /app directory. This file contains MySQL database connection details. Using these details, we connect to the MySQL database.

![](/assets/images/CTF-Writeups/1__M5cr0hVPkBHFpeGkiBDlGg.jpeg)

Inside MySQL, when we list the databases, we can connect to the database named superpass and view its tables. From the Passwords table, we retrieve the password for the user **“**corum**”**.

![](/assets/images/CTF-Writeups/1__TPNCeg__TztQBr9rLJevtIA.jpeg)

We SSH into the machine as corum. We can find the **user flag** under corum’s home directory.

![](/assets/images/CTF-Writeups/1__J__zvf9MyPdakKRjaW__QXLw.jpeg)

As the corum user, when we continue exploring the system, we notice a file named **test\_site\_interactively.py** under /app/app-testing/tests/functional. By reading the file, we see that it is used for testing the password manager website. The script reads credential information from creds.txt (which we cannot read directly), loads a Selenium web driver, and logs into the test version of the site.

![](/assets/images/CTF-Writeups/1__yQQyeCBG__MllHSOGIFXG__w.jpeg)
![](/assets/images/CTF-Writeups/1__Tkny50CqvcrBqqMAcYS__Iw.jpeg)

In Selenium setups, when Chrome runs for testing, it typically exposes a debugging port. From the code, we learn that **41829** is used as the debugging port.

![](/assets/images/CTF-Writeups/1__S6PqILImSl8qeA70GAnTwQ.jpeg)

By using **SSH port forwarding**, we can access this port from our own machine and reach the test page locally.

![](/assets/images/CTF-Writeups/1__s__Kxk__Jgp3eeXfs0TE6xPQ.jpeg)

In Chrome, we go to `chrome://inspect` and add `127.0.0.1:41829` under Target discovery. When we click Inspect, we can see that it takes us to the test page.

![](/assets/images/CTF-Writeups/1__UOr7Rx8hJq9R0KA60DL__LQ.jpeg)

On the test page, we obtain the password for the user edwards.

![](/assets/images/CTF-Writeups/1__ogsHeUzokACwsVKQYm5VAA.jpeg)

Using this password, we switch to the edwards user.

![](/assets/images/CTF-Writeups/1__dJ__n1dNROTj1g0D5tEDZ__g.jpeg)

By running `sudo -l`, we can see what edwards is allowed to do with sudo. According to the output, edwards can run sudoedit as the user dev\_admin to edit two different files.

![](/assets/images/CTF-Writeups/1__R__ytZYmtJqIPFyJPcekBNA.jpeg)

When we check the sudoedit version, we see that it is vulnerable to [**CVE-2023–22809**](https://security-tracker.debian.org/tracker/CVE-2023-22809). With this vulnerability, an attacker can inject extra arguments (using `--`) via user-provided environment variables; this allows edwards, as dev\_admin, to write to files beyond the two permitted ones.

![](/assets/images/CTF-Writeups/1__qWIYowyjY2e4MYZMVGR3Dg.jpeg)

Now let’s find a path from dev\_admin to root. When we check what files dev\_admin can execute, we see that /app/venv/bin/activate can be executed.

![](/assets/images/CTF-Writeups/1__4GVwnHdn1G53pJFOzv7NZw.jpeg)

This is interesting because we can access a file named test\_and\_update.sh on the system. This file runs every minute with root privileges and executes the activate binary (/app/venv/bin/activate).

![](/assets/images/CTF-Writeups/1____zwgTzIy8e2C__AE6qjz6lA.jpeg)

By abusing the vulnerability, we can supply this binary as an extra argument using `--`, allowing us to edit it and ultimately gain root privileges.

![](/assets/images/CTF-Writeups/1__N4sup7mN6l__503LFhrSDRA.jpeg)

We write /bin/bash at the top of the file and copy it under **/**tmp. Then we set the SUID bit on the copied file with chmod 4777.

![](/assets/images/CTF-Writeups/1__sXUeODbO57TJRto9OFNudA.jpeg)

After a few minutes, we can see the file appear under **/**tmp. When we run it with the -p flag, we successfully escalate to the root user. Finally, we can retrieve the **root flag** from /root/root.txt.

![](/assets/images/CTF-Writeups/1__VOiaIJg5k__g__GcX__Qv9zbA.jpeg)

Thanks for reading!