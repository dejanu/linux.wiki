### Dumb commands
**hosts**
```bash
[web] 
control ansible_host=hostname ansible_connection=ssh ansible_user=user_name ansible_ssh_pass=user_password

[targets]
target1 ansible_host=192.168.0.59 ansible_user=user_name ansible_ssh_pass=user_password

```

* Ping a target using ping module : `ansible target1 -m ping -i hosts -l target1`

* Create file on target using file module within a playbook:`ansible playbook -i hosts play_name.yml -e file_state=touch`  and passed the {{file_state}} variale from command line 

**play_name.yml**
```bash
-
  name: Play1
  hosts: all
  tasks:
    - name: Display resolv.conf contents
      command: cat resolv.conf chdir=/etc
    - name: Create a file on remote machine
      file:
        dest: /tmp/myfile
        state: '{{file_state}}'
      tags:
        - create-file
```



