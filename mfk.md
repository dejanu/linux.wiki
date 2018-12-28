# Setup Ubuntu in Oracle VirtualBox

Steps to install Ubuntu in Oracle Virtual Box (to run the ingdevcontainer)

Conventions:

- Execute this step
```console
$ Execute this on the ubuntu terminal prompt
```

* Replace the following placeholders:
    * **[CORPORATE KEY]** Your ING corporate key in lower-case (like `ab34ef`)
    * **[UBUNTU PASSWORD]** The password of your Ubuntu user you created (with the same username as **[CORPORATE KEY]**)  

## Install Virtual Box
Install Virtual Box and extensions (this is based on version 5.1.22 r115126 (Qt5.6.2)

## Download Xubuntu (or Ubuntu) 

There are two options:
- Use `Xubuntu` (**preferred**); this installs a 'lighter' window manager, for better performance
- Use `Ubuntu` (**legacy**); this is the OS that has been used from the start of ingdevcontainer

#### Xubuntu (preferred)
Download Xubuntu (this is based on xubuntu-16.04.3-desktop-amd64)

- Open browser to: 'http://nl.archive.ubuntu.com/ubuntu-cdimage-xubuntu/releases/16.04/release/'
- Click on the 'xubuntu-16.04.3-desktop-amd64.iso' button

#### Ubuntu (legacy)
Download Ubuntu (this is based on Ubuntu 16.04.2 LTS - ubuntu-16.04.3-desktop-amd64)

- Open browser to: 'https://www.ubuntu.com/download/desktop'
- Click on the 'Download' button
- Click 'Not now, take me to the download'
- Download 'Ubuntu 16.04 LTS "Xenial Xerus"'

## Create Virtual Machine

- Open 'Oracle VM VirtualBox Manager'
- Click 'New'

('Create Virtual Machine' window opens)

- Name: `devbox`
- Type: 'Linux'
- Version: 'Ubuntu (64-bit)
- Click 'Next >'

- Memory: `8096 MB`
- Click 'Next >'

- Select: 'Create a virtual disk now'
- Click 'Create'

- Hard disk file type: 'VDI (VirtualBox Disk Image)'
- Click 'Next >'

- Storage on physical hard disk: 'Dynamically allocated'
- Click 'Next >'

- File location and size: `devbox`, `80 GB`
- Click 'Create'

## Install Ubuntu

- Select the 'devbox' virtual machine
- Click 'Start'

- In the 'Select start-up disk' popup:
- Select the downloaded Minimal Ubuntu image: ubuntu-16.04.3-desktop-amd64 (using the file browser icon)
- Click 'Start'

- Click 'Install Ubuntu'
- Check 'Install third-party software for graphics and Wi-Fi hardwarde, Flash, MP3 and other media'
- Click 'Continue'

- Select 'Erase disk and install Ubuntu'
- Click 'Install Now'
- Click 'Continue'

- Select 'Netherlands Time'
- Click 'Continue'
- Click 'Continue'

- Enter:
    Your name: <Full Name>
    Your computer name: `devbox`
    Pick a username: **[CORPORATE KEY]**
    Choose a password (this will be your **[UBUNTU PASSWORD]**) / Confirm your password: ...
- Click 'Continue'

- Click 'Restart Now'

In the 'devbox [Running]' menu:
- Select 'Devices' -> 'Optical Drives' -> 'Remove disk from virtual drive' 
  (skip this if the installation automatically unmounted it)
- In the 'VirtualBox - Question' popup
- Select 'Force Unmount'

In the 'Finish the installation window':
- Select 'Continue'
- Hit the 'Enter' key

(system is rebooting)

An issue has been identified during reboot. You may see a
`intel_rapl no valid rapl domains found in package 0` message. In that case:
    - Reset the virtual machine (menu) -> Machine -> Reset...

- Login

An 'Information available' popup may appear after logging in. In that case:
    - Click 'Run this action now'
    - Click 'Update'
    - Click 'Close'
    - Click 'Close'

In the 'devbox [Running]' window menu:
- Install guest additions:
- Devices -> Insert Guest Additions CD Image...

Two thing may happen, a) the CD is started automatically or b) it must be done manually. 
M
* CASE A: The CD is started automatically:
    - Click 'Run' (in the popup)
    - Enter password
    - Click 'Authenticate'
    - Press return in the Terminal window


* CASE B: The CD does not start automatically:
    - Open a Terminal Emulator (click the Xubuntu logo, a mouse, in the top-left, Click on 'Terminal Emulator')
```console
$ cd /media/[CORPORATE KEY]
$ ls 
  (this shows the VBOXADDITIONS folder with a version number
$ cd <the VBOXADDITIONS name with version>
$ ./autorun.sh
```
    - Press return in the Terminal window

Remove the CD:
- Select 'Devices' -> 'Optical Drives' -> 'Remove disk from virtual drive'
- In the 'VirtualBox - Question' popup
- Select 'Force Unmount'

Enable the clipboard:
- Devices > Shared Clipboard > Bi-directional

## Configure Network / Port Mapping

In the 'devbox [Running]' window menu:
- 'File' -> 'Preferences'
- In the 'VirtualBox - Preferences' windows
- Select 'Network'
- In the 'Network' panel
- Select 'NAT Networks' tab
- Click on the 'Screwdriver' icon
- In the 'NAT Network Details' popup:
- Click on the 'Port Forwarding' button
- In the 'Port Forwarding Rules' window

- Click on the green 'Add' icon on the right
- Enter the following details
  - Name: `SSH`
  - Host IP: `0.0.0.0`
  - Host Port: `8022`
  - Guest IP: `0.0.0.0`
  - Guest Port: `22`
- Click 'OK'

- Click on the green 'Add' icon on the right
- Enter the following details
  - Name: `SSH-DEVELOP`
  - Host IP: `0.0.0.0`
  - Host Port: `8023`
  - Guest IP: `0.0.0.0`
  - Guest Port: `8023`
- Click 'OK'

- Click 'OK'
- Click 'OK'

- Open a command prompt in Ubuntu
```console
$ sudo shutdown now
```

(virtual box machine stops)

## Configure cpu and mem

Add video memory (and multiple monitors) and processors. In 'Oracle VM VirtualBox Manager':

- Select the 'devbox' virtual machine
- Click 'Settings'
- Select the 'System' panel
- Processors: `4`
- Select the 'Display' panel
- Video memory: `128 MB`
- Monitor Count: `2`
- Click 'OK'
- Click 'OK'

## Configure share

- Share files with the host (mac users can also use sshfs with osxfuse)
- On the host: Create a c:\host directory and add all permissions to the 'Users' group
- In 'Oracle VM VirtualBox Manager':
- Select the 'devbox' virtual machine
- Click 'Settings'

- Select the 'Shared Folders' panel
- Click the 'Add' icon (on the right);
- Folder Path: `C:\host`
- Folder Name: `host`
- Check 'Auto-mount'
- Check 'Make Permanent'
- Click 'OK'
- Click 'OK'

(in the terminal window)

```console
$ sudo usermod -a -G vboxsf $USER
```
    
Edit fstab

```console
$ sudo vi /etc/fstab
```
    
Add the following lines and replace **[CORPORATE KEY]**:
>>>
```
# Virtual box host share
host /host vboxsf uid=[CORPORATE KEY],gid=[CORPORATE KEY] 0 0
```
>>>

Edit the modules:

```console
$ sudo vi /etc/modules
```   
    
Add the following lines:
>>>
```
# Virtual box host share
vboxsf
```
>>>

[Now configure the ing dev container](configure-ing-dev-container.md)