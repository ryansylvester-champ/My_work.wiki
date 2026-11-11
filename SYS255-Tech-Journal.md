## SYS255 Techjournal

## Lab 01 | Environment Setup

Setup link to the environment setup without revisions: https://docs.google.com/document/d/1eSj07HNVOPBqB_VniWFFeY2z1ygoeIft98419GKy8EQ/edit?tab=t.0#heading=h.23gysb7e448l

All steps leading to the setup of pfSense in the Windows GUI have been verified and work.

Issues that had occurred were solved with the revisions implemented within this journal


Revisions: 

**After this point is where most changes occur!**

<img width="614" height="516" alt="{05F7E8C2-7B9B-4D7F-AC7B-AC57E4362EF4}" src="https://github.com/user-attachments/assets/a528f13d-92b0-48af-acb3-f1d04669e994" />

Use the same password you used when logging into the PfSense console.

The following are screens where you need to change the default.

Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN

System Wizard: General Information

Hostname: fw1-yourfirstname

Domain: yourfirstname.local

Primary DNS: 8.8.8.8

**Change: add another (secondary) DNS server: 1.1.1.1 (This may need to be done after the wizard is completed)**

System Wizard:  Configure WAN Interface

RFC1918 Networks:  Uncheck "Block private networks from entering via WAN"

System / User Manager:  Set Root Password

Up to you. If you set it, then you need to remember it!

**Change: After using the setup wizard follow additional steps**

**Change: Make sure DNS resolver is enabled**

**Change: In Status section within pfSense GUI the DNS resolver settings can be changed**

**Change: Please Enable forwarding mode within the DNS resolver settings**

## Lab 02 | DNS + ADDS Role

Setup link without revisions to Lab 02: 
https://docs.google.com/document/d/1PMaBX87C5UsHKh2UpCz3HjVYSaGoJ4-EZY6ApTG_SGk/edit?usp=sharing

No major revisions were needed within this lab

**I had one issue occur in the lab regarding the PTR records when attempting to set them up and refreshing DNS Manager within the created reverse lookup zone. I fixed this by manually creating the records, ensuring I had the correct IPs for fw01 and ad01.**

## Lab 03 | Lab 03 - Linux

Setup link without revisions to Lab 03: 
https://docs.google.com/document/d/1u9LO1_F-x0SPVf8MkWTx9fLTWQTzuaPpvvy55Ptgq44/edit?usp=sharing

**Work in progress!**

## Lab 04 | DHCP

Setup link without revisions to Lab 04:
https://docs.google.com/document/d/1AOOrpHuVfr6-MCAAcZeBo_mzW1FA5hODTvDIKxgVigs/edit?usp=sharing

**Work in progress**

## Securing SSH

**To secure SSH for remote root access on Rocky**

- Open AD01 VM and open Putty

- Connect to dhcp01 with Putty

- Log into user (My case would be "ryan")

- Run sudo nano /etc/ssh/sshd_config

- In the file find PermitRootLogin

- Remove the hashtag '#' and replace 'prohibit-password' to 'no'

- Save the config by ^X and saving the file with 'y'

- Next use the command 'grep -ri permitrootlogin /etc/ssh/sshd_config /etc/ssh/sshd_config.d/'

This verifies for drops in overrides

- If the output is a yes change it to no

- Then use 'sudo systemctl restart sshd'

- Try logging in as root after

## WeekLab 5 | ADDS and Group Policy

Setup link without revision to Lab05:
https://docs.google.com/document/d/1gfs-4Md2Gofw5dHeazDz67lo_tKT1wWV6wZaCgIGsXY/edit?tab=t.0

**Work in progress**

## Lab 06 - Lab Server Core & Remote Administrator Tools

Setup link without revisions to Lab06:
https://docs.google.com/document/d/1Q3wM4evG6nTuTMh3jGMPYa4qeb-D57LxxMY2Hk9rL24/edit?usp=sharing

**Work in progress**

## Apache Lab 

Setup link without revisions to Apache Lab: 
https://docs.google.com/document/d/1DiUCe3i7K7S70K37vuM7lvb3iTzCGoLkMUxqGwKzjDc/edit?tab=t.0#heading=h.mltp8un1pkbu

**Work in progress**

## Linux domain join

**Work in progress**


