## Introduction
It intercepts traffic by performing a man-in-the-middle attack using ARP poisoning and then replies DNS queries with a desired IP. It requires Scapy library for packet crafting.

## Prerequisites 
The program needs the following parameters to work: 
* Local machine's IP and MAC address. 
* Victim's IP and MAC address.
* Router's IP and MAC address. 
* Target's IP. (If you want to see results I recommend to use rema1000.dk IP -> 54.194.124.171)


**How to find your local IP and MAC**

`$ ifconfig` 

**How to find your Gateway IP and MAC**

`$ ip route ` Show entries in the kernel routing table

`$ arp ` Print the current content of the table, it should be the router Address and HWaddress (MAC)

**How to find your Victim IP and MAC**

`$ sudo nmap -sn 192.168.28.0/24` This will print the MAC addresses and IP of all available hosts. 

Please substitute your network identifier and subnet mask, remember to substitute the last number of your IP by 0. 
The option `-sn` tells Nmap not to do a port scan after host discovery, and only print out the available hosts that responded to the scan.

**Enable IP forwarding**
If enabled incoming packets will be forwarded according to the routing table, otherwise our local machine would block the connection of the victim. This is necessary because we want to intercept any DNS query without affecting the rest of the connection.

`sudo bash -c 'echo 1 > /proc/sys/net/ipv4/ip_forward'`

[![](http://img.youtube.com/vi/FGo85xs82-A&feature=youtu.be/0.jpg)](https://www.youtube.com/watch?v=FGo85xs82-A&feature=youtu.be)

