_CURL specify multiple url in the same command vs WGET when you want to download files_  


**GET:**

with JSON:

`curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://hostname/resource`    

with XML:

`curl -H "Accept: application/xml" -H "Content-Type: application/xml" -X GET http://hostname/resource`   

**POST:**

For posting data:

`curl --data "param1=value1&param2=value2" http://hostname/resource`      


For file upload:
`curl --form "fileupload=@filename.txt" http://hostname/resource`       
`curl -T "{$(echo *.txt | tr ' ' ',')}" ftp://XXX/ -user YYY`  

RESTful HTTP Post:

`curl -X POST -d @filename http://hostname/resource`

   
For logging into a site (auth):

`curl -d "username=admin&password=admin&submit=Login" --dump-header headers http://localhost/Login`  
`curl -L -b headers http://localhost/`   


**Save the content to a file ** 
`curl -o website https://domain.com`   


***
**ssh into VM:**   
1. add etho0 into /etc/network/interfaces file:  
`auto eth0`  
`allow-hotplug eth0`   
`iface eth0 inet dhcp`   

2. in the /etc/init.d/ dir you have all the scripts used when the system boots:   
`/etc/init/d/networking {start|stop|reload|restart}`     

3. The DNS settings are in /etc/resolv.conf   

4.  OpenSSH server reads a configuration file when it is started. Usually this file is /etc/ssh/sshd_config:   
`PermitRootLogin yes`