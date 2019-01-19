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

Without using the rule, the victim can be happily searching in google when in some occasions will be redirected to our target IP.  


## Checks 
In this section I want to show a few screenshot that verify that the program is running how it is supposed to run. 
### ARP poisoning check: 
![](https://github.com/ncoconut/SCS_Project/blob/master/images/wireshark_arp.PNG)
Here we can see how the attacker (which has a MAC ended in f6) is continuously sending to the victim (MAC ended in f2) and the gateway (MAC ended in e1) ARP is-at messages with its own MAC address. Also a nice warning message that show that something is duplicated. 

### DNS responses
The image show the fake DNS sent to the victim 
![Fake DNS](https://github.com/ncoconut/SCS_Project/blob/master/images/fake_answer_notes.png)


The next two following images show how the good DNS response goes from the Gateway to the attacker and from the attacker to the Victim. 
![From gateway to attacker](https://github.com/ncoconut/SCS_Project/blob/master/images/good_answer_from_Router_to_attacker.PNG)

![From attacker to victim](https://github.com/ncoconut/SCS_Project/blob/master/images/good_answer_from_attacker_to_victim.PNG)

# Videos showing the attack and defense
Links to youtube:
* Short video showing the attack: 
[Attack version 1](https://youtu.be/IPfoan0XQ7k)

* Short video showing the attack using the iptables rule: [Attack version 2](https://youtu.be/WtMVBYqcdCc)

* Video that show the defense for the attack (the defense will be explained during the exam, so it is an spoiler):
[Defense ](https://youtu.be/EnCiSo_PTa4)
