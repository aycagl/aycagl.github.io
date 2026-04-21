---
title: HTB — Eureka Writeup

date: '2025-10-04T21:55:20.454Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - HackTheBox
header:
  # image: /assets/images/CTF-Writeups/1__M4VHj__mp5TNIRgnj3Too9A.png
  teaser: /assets/images/CTF-Writeups/1__M4VHj__mp5TNIRgnj3Too9A.png
---

Hello everyone, in this writeup, I am presenting the solution for the Eureka machine in HackTheBox. Eureka is a hard-level Linux machine.

Enjoy reading!


Nmap scan was performed against the machine. The scan showed ports 22 (SSH) and 80 (HTTP) open. Because anonymous SSH login was not available, we decided to proceed via port 80.

![](/assets/images/CTF-Writeups/1____b1LRp3YHp__oR8bxEj6n5w.jpeg)

For DNS resolution the IP and domain were added to the _/etc/hosts_ file.

![](/assets/images/CTF-Writeups/1__u5iVGKrD3SlBhrNyyJ__9Kg.jpeg)

When the web page was visited, many input fields were observed. Examples include email subscription, registration and comment forms.

![](/assets/images/CTF-Writeups/1__6l18m38DBbXyTTw3NOxrng.jpeg)

A directory scan was performed using Gobuster.

![](/assets/images/CTF-Writeups/1__JpjwFYJCcSV8YrbZM6HLpg.jpeg)

The discovered directories were inspected. None of the inspected directories revealed a way to log into the system. The user input fields on the site were tested with SQL injection and XSS payloads but no vulnerabilities were found.

![](/assets/images/CTF-Writeups/1__QlZ0s__Ck49us4tJcNk3mrA.jpeg)

A full-port Nmap scan was then run for more detail. In addition to the previously seen results, port 8761 was observed to be open.

![](/assets/images/CTF-Writeups/1__w00bpBlY8UbfwZcwMtF3JQ.jpeg)

A web search for services on port 8761 showed that Spring Cloud Eureka commonly runs on that port. Eureka is a service-discovery tool used in microservice architectures. Through its interface it is possible to view registered services, connection details, and management functions \[1\].

A deeper directory scan for Spring Boot endpoints was done using Feroxbuster with the SecLists wordlist file _spring-boot.txt_ .

![](/assets/images/CTF-Writeups/1__mLpcI1QUk0jA8CRZuNQ1Uw.jpeg)

The scan showed the common _/actuator/_ endpoint for Eureka Server. In particular, the _/actuator/heapdump_ file stood out. That file contains a memory dump of the running application. Sensitive information can sometimes be obtained from such dumps.

![](/assets/images/CTF-Writeups/1__03oQiWxEBJX9XV3tEybt2Q.jpeg)

When the heapdump file was analyzed and host information was extracted, a Base64-encoded password was found.

![](/assets/images/CTF-Writeups/1__1stlzSsKzLtxqiZcvJ1X7Q.jpeg)

After decoding that password, likely username and password information for an internal user were obtained.

![](/assets/images/CTF-Writeups/1__hStO7pTfHrEQFrUJwpSKtg.jpeg)

Further searches were performed on the heapdump to find more credentials. Searching for the discovered username revealed a localhost entry.

![](/assets/images/CTF-Writeups/1__nTk3i5ZBbvlGyaEe3nEMVw.jpeg)

Separately, searching directly for the string _password=_ revealed username and password data for another user named Oscar.

![](/assets/images/CTF-Writeups/1__pv__SrQeWnH__K5n7uiqDutw.jpeg)

Using the username and password recovered for Oscar, SSH connection was made.

![](/assets/images/CTF-Writeups/1__KggV2__xr9B0NNrXAE0aQKg.jpeg)

Probably, the user flag is located under a different account on the system. Therefore, attempts were made to change users on the system. From the Spring scans, the _/actuator/env_ path was examined and an interesting location was found.

![](/assets/images/CTF-Writeups/1__C0ZN5I3VRjevhBYdQXXCOw.jpeg)

When the file at that location was read via the SSH connection, application configuration details were discovered. Those details showed the application was using a MySQL database.

![](/assets/images/CTF-Writeups/1__GgrzmdRdjrz36THmhYe1gw.jpeg)

By connecting to the database, email addresses and hashed passwords for several users were obtained.

![](/assets/images/CTF-Writeups/1__QiHBzcJ5BHV6uQsRcw7bGQ.jpeg)

The collected email-and-hash pairs did not yield results. Even after attempting cracking with Hashcat and John, the hashes could not be cracked.

At this point we revisited the earlier localhost information. SSH port forwarding was used because the Eureka interface was only accessible from localhost. With the access we already had, SSH port forwarding was used to bypass this restriction and reach the closed service from our machine. The target machine’s port 8761 was forwarded to our local machine so it could be accessed as if it were local.

![](/assets/images/CTF-Writeups/1__UJynE__A1VSkyh6MmDs6__8w.jpeg)

This allowed access to the Spring Boot admin panel at _localhost:8761_ from our machine. The credentials found earlier were used to log in.

![](/assets/images/CTF-Writeups/1__xhOWRlWj__ggyV2hHVgoI__w.jpeg)

Research into Eureka’s endpoint structure showed the _/eureka/apps_ path \[3\].

![](/assets/images/CTF-Writeups/1__W4WBhyV9AV6sop5d2H3vMg.jpeg)

At that endpoint, information about the user-management service was available.

![](/assets/images/CTF-Writeups/1__ugkKyG55y9Rjic12KJyIAg.jpeg)

Further research revealed a way to perform service spoofing \[4\]. Eureka’s registration mechanism was targeted: microservices normally register themselves with Eureka by reporting “I run at this IP and port.” By abusing this mechanism, a fake service called _USER-MANAGEMENT-SERVICE_ was registered. As a result, other components in the system connected to this fake service and credentials were sent to a netcat listener opened on the host.

![](/assets/images/CTF-Writeups/1__I0ONz6CeFVBmO2NHRMBfXw.jpeg)
![](/assets/images/CTF-Writeups/1__q0M5CQS1DrX__66G4XysqMw.jpeg)

Using this method, SSH credentials for the _miranda-wise_ user were captured. When decoded with Burp Suite’s URL decoder the password was recovered exactly.

Using those credentials, SSH connection was made to _miranda-wise_.

![](/assets/images/CTF-Writeups/1__Shv6f8r0cNvlm__zNKig8Ew.png)

### Privilege Escalation

To escalate privileges, the system was checked for sudo rights; the user did not have sudo access.

Similarly, there were no usable SUID binaries available to the user.

Crontabs on the system were examined. Logs kept by the cloud-gateway web component were observed to be updated every minute.

![](/assets/images/CTF-Writeups/1__ZW61ruxupNjhSYaMfeo0MA.png)

The log-analysis script contained a vulnerability in its code:

![](/assets/images/CTF-Writeups/1__DhaHrgkSLgVExZzmtvKX8w.png)

When comparing the _Status:_ values, the script uses _\[\[ “$existing\_code” -eq “$code” \]\]_ . However, the log contents are passed into the script in a way that allows _$(…)_ expressions written in the log to be executed as Bash command substitution. Therefore by inserting a line such as _HTTP Status: x\[$(cp /bin/bash /tmp/bash; chmod u+s /tmp/bash)\]_ into the log, the script will execute that command with the privileges of the process running the script.

![](/assets/images/CTF-Writeups/1__VqIbo__oEnpY33xjw8McXrA.png)

A copy of _/bin/bash_ was written to _/tmp/bash_ and its SUID bit was set. Because the copied bash had the SUID bit, it could be executed to obtain a root shell.

Within one minute, the copied _bash_ appeared under _/tmp_. As a result, a root shell was obtained and the root flag was recovered.

![](/assets/images/CTF-Writeups/1__l2BMS7ftiWGS66O1YdhMpA.png)

### Resources

1.  Spring. (n.d.). _Spring Cloud Netflix documentation_. Spring.io. [https://docs.spring.io/spring-cloud-netflix/docs/current/reference/html](https://docs.spring.io/spring-cloud-netflix/docs/current/reference/html)
2.  Wiz. (2023, April 24). _Spring Boot actuator misconfigurations_. Wiz.io. [https://www.wiz.io/blog/spring-boot-actuator-misconfigurations](https://www.wiz.io/blog/spring-boot-actuator-misconfigurations)
3.  Netflix. (n.d.). _Eureka REST operations_. GitHub. [https://github.com/netflix/eureka/wiki/eureka-rest-operations](https://github.com/netflix/eureka/wiki/eureka-rest-operations)
4.  Backbase Engineering. (2023, May 16). _Hacking Netflix Eureka_. Backbase Engineering Blog. [https://engineering.backbase.com/2023/05/16/hacking-netflix-eureka](https://engineering.backbase.com/2023/05/16/hacking-netflix-eureka)