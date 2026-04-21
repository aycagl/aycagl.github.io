---
title: HTB — Puppy Writeup

date: '2025-10-03T12:54:32.395Z'
categories:
  - CTF Writeups
tags:
  - CTF Writeups
  - HackTheBox
header:
  # image: /assets/images/CTF-Writeups/1__JTMGDxOU4sYplnwIy__T1YA.png
  teaser: /assets/images/CTF-Writeups/1__JTMGDxOU4sYplnwIy__T1YA.png
---

Hello everyone, in this writeup I will explain the solution for Puppy HackTheBox machine. Puppy is a medium level Windows machine.

Enjoy reading!


We start by scanning all ports with Nmap. According to the results, many services are open such as DNS, Kerberos, LDAP, SMB, etc. This indicates that the machine is a Domain Controller in an Active Directory environment.

![](/assets/images/CTF-Writeups/1__VBOSoGfuruFyj0asXlnT1g.jpeg)

Using the given default credentials to connect over SMB, the SYSVOL share stands out.

![](/assets/images/CTF-Writeups/1__JCatw4ALt6Jjo3BQaPjENg.jpeg)

We copy all files under the SYSVOL directory to our own machine.

![](/assets/images/CTF-Writeups/1__aiUVQQ____8M9c76SK2nu2dw.jpeg)

Before analyzing the files taken from SYSVOL, we use Impacket’s GetADUsers over LDAP to extract the user inventory. The goal here is to connect to the domain controller and return user objects and important attributes from Active Directory. The output shows multiple users on the system, including an admin.

![](/assets/images/CTF-Writeups/1__QSBNkrJ8SuhDq__lwHqP0bw.jpeg)

When we try to log in over WinRM with the user Levi, we see that they are not authorized.

![](/assets/images/CTF-Writeups/1__GuojP3homsTy3JhzSjjkrw.jpeg)

Since we cannot log in to WinRM with the user we have, we continue through SMB. When examining the files taken from SMB, we see that the user Levi is a member of the HR group.

![](/assets/images/CTF-Writeups/1__QX6k0sgdTHQJOdFFbpmjgA.jpeg)
![](/assets/images/CTF-Writeups/1__oZrHU__4ejzB3g1031P1O1g.jpeg)

We also see that the HR group has write permissions over the Developers group.

![](/assets/images/CTF-Writeups/1__j6VkJqbHxmnuQlN__DPgGdg.jpeg)

These relationships are seen more clearly using BloodHound. Levi is a member of HR, and the HR group has GenericWrite privileges over Developers. In this case, users in the HR group can modify the membership of the Developers group.

![](/assets/images/CTF-Writeups/1__UgKxp5Yy5kXX__aN__bp__WEA.png)
![](/assets/images/CTF-Writeups/1__iCQmsKMUY2ElTLtB8mUhMA.png)

With this information, we add the user Levi to the Developers group.

![](/assets/images/CTF-Writeups/1__SQo1QUXJl5eG083RnTvhNw.jpeg)

When we log back into SMB with Levi, we access important files under the /DEV directory.

![](/assets/images/CTF-Writeups/1__ET6kWSqKi2ZnvNk2xYElPA.jpeg)
![](/assets/images/CTF-Writeups/1__W9UWtRPBMNUqrRJKZJxNfw.jpeg)

Among the files obtained, recovery.kdbx is a KeePass 2.x database file. Its password is cracked using keepass2john.

![](/assets/images/CTF-Writeups/1__Sa0FRmPwaR4FOgKO__yBseA.jpeg)

By decrypting the password of “recovery.kdbx”, we open the database. Inside, we see users and their passwords.

![](/assets/images/CTF-Writeups/1__VjXiYk__JQewWY__RNeqZ5lw.jpeg)
![](/assets/images/CTF-Writeups/1__DJumx3n__bvnojvRTeNA6__w.jpeg)

Using the recovered password belonging to Antony Edwards, we can log in over SMB.

![](/assets/images/CTF-Writeups/1__VSac3TH00PBZdYQ1OcoBuQ.jpeg)
![](/assets/images/CTF-Writeups/1__IkhoN87uMLN6Q70gTggsbQ.jpeg)

From the files taken under that user, we run the BloodHound collector to map the domain. When a Kerberos TGT cannot be obtained, the tool automatically falls back to NTLM and collects the information into a single zip file.

![](/assets/images/CTF-Writeups/1__rA8nH__YhLB5AqYwx4T3oCw.jpeg)

When the zip file is analyzed in the BloodHound interface, we find that the user Edwards is a member of the Senior Devs group and that this group has privileges over the user Adam Silver.

![](/assets/images/CTF-Writeups/1__ShOR0OAHBBPKpkCQu6X5wQ.jpeg)

With this privilege the password of the user Adam Silver is changed.

![](/assets/images/CTF-Writeups/1__Xqn__ld4LL8xRRRyqQ6__G0g.jpeg)

Using ldapsearch to examine the Adam Silver account, we see that the account is disabled (userAccountControl value 66050; 66048+2, where the +2 bit is the account disable bit). The AccountDisable bit is cleared, the value is set to 66048 and the user is activated.

![](/assets/images/CTF-Writeups/1__8dMsn2Y6DAb__k3W58kRkGQ.jpeg)
![](/assets/images/CTF-Writeups/1__dT6TawyNBTOus__OeJVBgxQ.jpeg)

Using Evil-WinRM, we gain access to the system as the user Adam Silver.

![](/assets/images/CTF-Writeups/1__6rDOHEib1b1h00dkAbIUBg.jpeg)

As a result, we obtain user.txt on the user’s Desktop.

![](/assets/images/CTF-Writeups/1__DvzGgIET5R7TKhKO__u1Bsg.jpeg)

### Privilege Escalation

When exploring the system, we see a zip file under C:\\Backups.

![](/assets/images/CTF-Writeups/1__rciSfOEnIZPIhnwfx2oSaA.jpeg)

When we download and examine the file on our own system, we access the username–password information belonging to the user steph.cooper.

![](/assets/images/CTF-Writeups/1__2G7e7wzSelsgMWCaRVYhOg.jpeg)

When we connect with the user steph.cooper over WinRM, we find two important files under the user’s Documents directory. Of these files, masterkey.b64 is the base64-encoded form of the master key file. cred.b64 is the base64-encoded form of the credential file. The hidden part inside is the DPAPI blob. The DPAPI blob is the portion where the actual data is encrypted using the master key.

![](/assets/images/CTF-Writeups/1__Tvp9C6ojaZosXkIcs8A3fA.jpeg)

We obtain the user’s SID.

![](/assets/images/CTF-Writeups/1__ysBe5__o24xd4Bjujm5C7xw.jpeg)

The user’s master key is protected with a key derived from the password and the user’s SID is also involved in the derivation. Therefore, we give both the password and the SID to the dpapi.py masterkey command. The script decrypts the encrypted key in the master key file and returns the raw master key (hex).

![](/assets/images/CTF-Writeups/1__bHd__dpL1UqIB5G4MiKOTmg.jpeg)

With the found master key, we decrypt the credential file; we discover steph.cooper\_adm and its password and reach the actual information.

![](/assets/images/CTF-Writeups/1__gVqh0vRCaDVIzMBcztDq9w.jpeg)

When we log in over WinRM with steph.cooper\_adm, we obtain the root flag.

![](/assets/images/CTF-Writeups/1__UFUzWITKtWk7hxMDjUsQhw.jpeg)