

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
