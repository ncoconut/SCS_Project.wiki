## Introduction
It intercepts traffic by performing a man-in-the-middle attack using ARP poisoning and then replies DNS queries with a desired IP. It requires Scapy library for packet crafting.

## Prerequisites 
The program needs the following information: 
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

## Explaining the attack 
Before launching the attack, the victim is communicating with the gateway as usual. The following image shows the situation
![Initial status](https://github.com/ncoconut/SCS_Project/blob/master/initial.PNG)
The first part of the attack consist of ARP poisoning, in which the attacker will send ARP "is-at" replies (with nobody asking) to the victim and the gateway, to modify the information in the ARP table, as can be seen in the next image 
![ARP poisoning](https://github.com/ncoconut/SCS_Project/blob/master/arp.PNG)
Note: if you look at the code, you can notice that ARP packets are sent in layer 2, that is where ARP protocol operates. 

Once the attacker is in the middle the connection, it will filter the packets from the victim on port 53 and UDP (which correspond to the Domain Name System), looking for DNS query. The attacker will respond the DNS query using the target IP chosen before. But the attacker will forward the DNS query to the gateway, which will send a correct DNS respond, and once again the attacker will send the correct packet to the victim. 



