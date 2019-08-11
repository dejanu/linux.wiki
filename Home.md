_CURL specify multiple url in the same command vs WGET when you want to download files_  
```
-i include headers
-I = -X HEAD, but might not be implemented
-s silent
-v verbose
-o output
 
-H set header
-X set http verb
-d set data (body)
```
**BASIC auth**
`curl http://name:passwd@machine.domain/full/path/to/file` or specify user and password separately like in `curl -u name:passwd http://machine.domain/full/path/to/file`

**GET request and specify headers**

with JSON header:

`curl -i -H "Accept: application/json" -H "Content-Type: application/json" http://hostname/resource`    

with XML:

`curl -H "Accept: application/xml" -H "Content-Type: application/xml" -X GET http://hostname/resource`   

**POST:**

Request parameters:
`curl --data "param1=value1&param2=value2" http://hostname/resource`      


For file upload:
`curl --form "fileupload=@filename.txt" http://hostname/resource`       
`curl -T "{$(echo *.txt | tr ' ' ',')}" ftp://XXX/ -user YYY`  

RESTful HTTP Post:

`curl -X POST -d @filename http://hostname/resource`  
`curl -i -X POST -H "Content-Type: application/json" -d '{"name":"your_parameter"}' 127.0.0.1:5000/data/name` . 

curl sends POST requests with the default content type of `application/x-www-form-urlencoded`. If you want to send a json request, you will have to specify the correct content type header:

`curl -vX POST http://server/api/v1/places.json -d @testplace.json \
--header "Content-Type: application/json"` . 

**PUT**

curl -i -X PUT httpbin.org/put -H "Content-type:application/json" -d '{"hello":"world"}'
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