**Shell variables** . 
- are not inherited by processes launched by the current shell (by default the processes do not communicate between them) . 
```shell   
$ AGE=42; echo $AGE
42
$bash
$echo $AGE
...no output...
$exit
```   
`$ bash &` - will create a new process and it will send it to background; 
 
```shell
$ ps -f  
- bash (which is the login shell process) . 
  bash (which is the forked **fork() ** process from the login shell process) . 
```


The shell vars come from 3 sources:

 - Inherited from the environment when the shell was first invoked;
 - From startup files /etc/profile/, ~/.bash_profile, ~/.bashrc;
 - Set manually by the user from the shell prompt    

- Display all shell variables, run: `$ set `   

*** 
**Environment variables** .   
- are inherited by each launched process   
- Display all the env variables, run: `$ env` .   
- To make a shell variable an environment variable, run: `export var_name` . 

```shell   
$ AGE=42; echo $AGE
42   
$ export AGE
$bash
$echo $AGE
42
$exit
```  

