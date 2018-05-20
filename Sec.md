### Common threats:

1. Viruses,worms and trojans = malicious software and arbitrary code running on user device  
2. Spyware and adware = software installed on a user device that secretly collects information about the user  
3. Zero days or zero hour = an attack that occurs on the first day that a vulnerability becomes known  
4. DoS = attack designed to slow or crash app and processes on a network device  
5. Data interception and theft = capture private information from an organization network 
6. Identity theft = steal login credential of a user in order to access private data


***

### Address Resolution Protocol:  

_Process used to find a layer2 address (MAC) when a layer3 address (IP) is known_  == resolve IPv4 addresses to MAC addresses  

* Physical address (the MAC address) – Used for Ethernet NIC to Ethernet NIC communications on the same network.  
* Logical address (the IP address) – Used to send the packet from the original source to the final destination (could be another network).    

Ethernet Frame = Destination MAC | Source MAC | Source IP | Destination IP    

ARP messages are encapsulated directly within an Ethernet frame,ad includes target IP and MAC addresses.

If Destination IP is on remote network => Destination MAC will be the one of the Default Gateway (router which chooses the best path)    

If Destination IP is on the same network => Device will search the arp table for the destination IP address  

1. Search the arp cache `arp -a`:  
1.1 If Destination MAC is not there => send an ARP request ( Destination MAC (FF-FF broadcast) | Source MAC | Target IP | Target MAC) and the target machine will send and ARP reply as a unicast (Destination MAC|Source MAC| Source IP | Destination IP)  

# ARP spoofing (poisoning) -  attacker replies to ARP requests , giving his own MAC address, so the victim will have his arp cache with the wrong MAC address . ARP does not provide a method to authenticate  ARP replys.  
A mitigation technique is DYnamica ARP Inspection (DIA).







