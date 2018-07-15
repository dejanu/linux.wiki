(config)# hostname ceva  
(config)# ip domain-name  altceva.com
//FQDN =Fully Qualified Domain Name (hostnam + domain name) after the two config above   ceva.altceva.com   
(config)# crypto key generate rsa 2048     
response: %SSH-5-enabled: SSH 1.99   
(config)# ip ssh version 2    
//create local database with user and pwd   
(config)# username popescu secret cisco //with md5  
(config)# line vty 0 15     
(config-line)#login logout    
//the default transport protocol is all      
(config-line)#transport input ssh  
(config-line)#transport output ssh

 

***

Which two steps are required before SSH can be enabled on a Cisco router  
Give the router a hostname and domain name  
Generate a set of secret keys to be used for encryption and decryption     


***
*Login using another port besides 22 : `ssh user@192.168.1.1 -p 26` 





