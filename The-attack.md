# The attack 

Before launching the attack, the victim is communicating with the gateway as usual. The following image shows the situation
![Initial status](https://github.com/ncoconut/SCS_Project/blob/master/images/initial.PNG)

The first part of the attack consist of ARP poisoning, in which the attacker will send ARP "is-at" replies (with nobody asking) to the victim and the gateway, to modify the information in the ARP table, as can be seen in the next image
 
![ARP poisoning](https://github.com/ncoconut/SCS_Project/blob/master/images/arp.PNG)
Note: if you look at the code, you can notice that ARP packets are sent in layer 2, that is where ARP protocol operates. 

Once the attacker is in the middle the connection, it will filter the packets from the victim on port 53 and UDP (which correspond to the Domain Name System), looking for DNS query. The attacker will respond the DNS query using the target IP chosen before. But the attacker will forward the DNS query to the gateway, which will send a correct DNS respond, and once again the attacker will send the correct packet to the victim. 

![](https://github.com/ncoconut/SCS_Project/blob/master/images/DNS.PNG)

The image shows the situation, at the end the victim will receive two packets, one good and one wrong. 
The attacker can add the following rule in its iptable, so the packet won't be forwarded to the gateway and the victim won't receive a good response:

`iptables -A FORWARD -p UDP --dport 53 -j DROP`

The problem with this, as you can see the demonstration videos, is that the attack at the end is a denial of service. 

Without using the rule, the victim can be happily searching in google. When the victim tries to access webpages which have low security or not security at all, the victim will be redirected to our target IP.
