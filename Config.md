! For a switch to have an IP address , SVI (Switch Virtual Interface) must be configured, in order to manage the switch remotely.   
! **service password-encryption** = prevent all configured pwd to appear in plain text in config files  


## Cisco IOS modes:
1. User Exec Mode(monitoring "read/view only"):  
 `>enable` (go to next mode Privileged Exec Mode)  

2. Privileged Exec Mode(config and management cmds):  
`#configure terminal` (go to Global Configuration Mode)  

3. Global Configuration:   
`(config)# line console 0` (go to LINE CONFIG MODE)  
`(config)# interface vlan 1` (go to INTERFACE CONFIG MODE)  


## Cisco IOS interfaces:  
1. SVI (Switch Virtual Interface)  
2. VTY (Virtual Terminal)  
3. Console Interface 