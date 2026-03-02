## Lab 1: Intro to Packet Tracer

In this lab, we installed a Windows 10 VM and worked with Packet Tracer to learn about the basics of pinging and developing a LAN.

I found that using the ipconfig /all command and the ping command were very useful in this lab. And it will help me in the future with identifying ip addresses on endpoint devices and using the ping command to verify a connection.

I did run into one problem with the lab. When using the virtual machine and trying to install and use Packet Tracer, every time I would attempt to log into cisco it would get stuck in an infinite loading screen and never stop. I was able to work around it by using the pre installed packet tracer to finish the lab.

No further questions seen on lab

## Lab 2: Observing LAN Activity

In this lab, we installed Wireshark and used the command prompt to ping the default gateway in order to use Wireshark to analyze the packets. Of which we obtained both destination and source MAC addresses.

I found that using ipconfig /all and ping were vital commands to complete this lab. Especially using the command "ping www.timeslive.co.za", which taught me that I don't necessarily need to put an IP address to ping and can use a site as the destination address for the ping. 

I did not run into any major issues with this lab. Maybe some spelling mistakes in the command prompt, but nothing notable to report.

Questions for the lab,

Question: What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?

<img width="986" height="513" alt="image" src="https://github.com/user-attachments/assets/d81979ce-c510-4ba0-aaa0-24d3b1f29ca5" />

<img width="1005" height="749" alt="image" src="https://github.com/user-attachments/assets/87404d92-1e76-4e58-8e97-ba8b38023eb1" />

The image above shows the MAC address for the default gateway being: 52:55:0a:00:02:02

And it also shows the Mac address for the workstation, which is: 08:00:27:9A:0E:94

<img width="1030" height="776" alt="Screenshot 2026-02-02 140232" src="https://github.com/user-attachments/assets/04b898b8-2d57-47c8-8b7a-1dc19af58ff2" />

Compare the source/destination MAC address with the MAC addresses captured above. Are they the same or different? Discuss why they are the same or different.

<img width="1030" height="776" alt="image" src="https://github.com/user-attachments/assets/a7171eb8-9fea-4dfa-ae4f-a122d727fbc7" />

The source and destination MAC addresses are the same as those captured previously, but swapped. This is because the ping traffic is occurring within the same LAN, meaning even when pinging an external IP, the request will have to go through the gateway and not the remote servers, because MAC addresses only function on the same LAN. 

## Lab 3-1: ARP Observation

## Lab 3-2: Exploring Broadcast Domains

Deliverable 1: <img width="1071" height="806" alt="Screenshot 2026-03-01 205637" src="https://github.com/user-attachments/assets/34a9b16e-bdd8-4850-8198-f48a4077851e" />

What is the source MAC address? What is the destination MAC address?

Source MAC: 52:55:0a:00:02:02
Destination MAC: 08:00:27:9a:0e:94

Does the source MAC address look familiar from prior labs? Do you think it is the Google Server's MAC address?

Yes, the MAC addresses look familiar from the prior labs, as ping traffic occurs within the same LAN. Thus, I do not think that is Google Server's MAC address. As we know, the Destination MAC is the gateway's MAC address.

Deliverable 2: 



