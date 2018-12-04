It intercepts traffic by performing a man-in-the-middle attack using ARP poisoning and then replies DNS queries with a desired IP. 

The program needs the following parameters to work: 

* Victim's IP and MAC address.
* Router's IP and MAC address. 
* Local machine's IP and MAC address. 
* Target's IP. (If you want to see results I recommend to use rema1000.dk IP -> 54.194.124.171)


**How to find your victim IP and MAC**
In order to find the IPs and MAC addresses use the following nmap command: 

`$ sudo nmap -sP 192.168.28.0/24`
