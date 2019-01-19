# Checks 
In this section few screenshot are shown to verify that the program is running how it is supposed to run. 
### ARP poisoning check: 
![](https://github.com/ncoconut/SCS_Project/blob/master/images/wireshark_arp.PNG)
Here we can see how the attacker (which has a MAC ended in f6) is continuously sending to the victim (MAC ended in f2) and the gateway (MAC ended in e1) ARP is-at messages with its own MAC address. Also a nice warning message that show that something is duplicated. 

### DNS responses
The image show the fake DNS sent to the victim. Here the source IP is the gatewayIP but the real MAC address corresponds to the attacker
![Fake DNS](https://github.com/ncoconut/SCS_Project/blob/master/images/fake_answer_notes.png)


The next two following images show how the good DNS response goes from the Gateway to the attacker and from the attacker to the Victim. 
![From gateway to attacker](https://github.com/ncoconut/SCS_Project/blob/master/images/good_answer_from_Router_to_attacker.PNG)

![From attacker to victim](https://github.com/ncoconut/SCS_Project/blob/master/images/good_answer_from_attacker_to_victim.PNG)

In order to see who is the real sender and receiver is important to check the MAC address in the Ethernet layer.
