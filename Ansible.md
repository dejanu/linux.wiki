### 101

* Agentless (uses as transport layer Open SSH)


### Ad-hoc commands

* Can be used to reboot servers, copy files, manage packages and users etc: `ansible <HOST_GROUP> -m <MODULE> -a "ARGUMENTS"`

Create an inventory/host file:
```
### host
[web] 
controller ansible_host=hostname ansible_connection=ssh ansible_user=user_name ansible_ssh_pass=user_password

[targets]
target1 ansible_host=192.168.0.59 ansible_user=user_name ansible_ssh_pass=user_password

#variables
[web:vars]
all_file = /tmp/direct_file

[targets:vars]
target_file = /tmp/target_file
```

* Ping `target1` machine using `ping` module, -v for verbose : `ansible target1 -v -m ping -i ~/host `
* Execute ad-hoc command using `command` module, -a for arguments: `ansible target1 -m command -a "who" -i ~/host` 
* Copy  file `.gitconfig` using `copy` module: `ansible target1 -m copy -a "src=/home/user/alex/.gitconfig dest=/tmp/.gitconfig" -i ~/host`

* **flags** : for dry-run `--check` without making any changes e.g: `ansible target1 -m copy -a "src=test_file dest=/bin/test_file" --check --diff -i ~/host`, and in order to see the changes used `--diff` flag.


### Ansible playbook

1. Playbook = Single YAML file that describe the work-flow
2. Play = set of taks to be run on hosts
3. Task = action to be performed on host (execute a command, a module, run a script, install a package, restart the server) aka module

* Create file on target using file module within a playbook:`ansible playbook -i ~/host play_name.yml -e file_state=touch`  and passed the {{file_state}} variable from command line 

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
* Select play from playbook using tags:`ansible playbook -i hosts play_name.yml --tags create-file -e file_state=touch`  
! Also we can use `--skip-tags` flag     

* Playbook which uses variables from inventory to delete file from target:
**play_name.yml**
```bash
---
- hosts: target1
  tasks:
  - name: create a file via ssh
    file:
      dest: '{{target_file}}'
      state: absent
```

***

### Test/verify/lint playbooks

1) Dry Run using check module: `ansible-playbook foo.yml --check` or just syntax check it `ansible-module foo.yml --syntax-check`

2) Linter: ansible molecule to test your ansible roles: `pip install molecule`  

3) List playbook tags: `ansible-playbook --list-tags playbook.yml`
***

### Run Root

* Simplest way to run tasks as root is using the flag `-K` or`--ask-become-pass` e.g.: `ansible-playbook -i hosts install_jenkins.yml --ask-become-pass`  

* Configure the remote user that ansible uses, mainly this means `visudo` of `/etc/sudoers`, and add 
```
# Allow osboxes_user to run any commands anywhere
 osboxes_user ALL=(ALL:ALL) ALL

#Same thing without a password
%wheel ALL=(ALL) NOPASSWD: ALL
```
Also add the user to wheel group `$ usermod -aG wheel USERNAME`

