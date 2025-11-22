<p1 align=center>

|      **_Table of contents:_**        |
| ------------------------------------ |
|       [Recommended Installation Configuration](#Recommended-Installation-Configuration)        |
|       [Drive configuration](#Drive-Configuration)        |
|       [Git/Github setup](#Github/Git-setup)        |
|       [Network configuration](#Connecting-to-the-internet)        |


</p1>

***

#### Recommended Installation Configuration

`archinstall` is a helper library which automates the installation of [Arch Linux](https://wiki.archlinux.org/title/Arch_Linux). Below are the recommended variables to choose for the best user experience.

|  |  |
|--|--|
| Archinstall language | **USER_DEFINED* |
| Keyboard Layout      | **USER_DEFINED* |
| Mirror Region        | **USER_DEFINED* |
| Locale_Language      | **USER_DEFINED* |
| Drives               | See [Drive Configuration](#Drive-Configuration) |
| Bootloader           | _**Grub**_ |
| Swap                 | _**True**_ |
| Hostname             | **USER_DEFINED* |
| Root Password        | **USER_DEFINED* |
| User Account         | **USER_DEFINED* |
| Profile              | _**Desktop > Hyprland**_ |
| Audio                | _**PulseAudio**_ |
| Kernels              | _**Linux**_ |
| Additional Packages  | **USER_DEFINED* |
| Network Configuration| _**NetworkManager**_ |
| Timezone             | **USER_DEFINED* |
| Automatic Time Sync  | True |

* Keep the rest of the items as default and finally hit _**Save Configuration > Save all**_ > _**Save**_ to /home.

***

#### Drive Configuration

> I recommend making 2 partitions on your drive. One is _boot_, and the other is _root_. 

##### Boot partition

```
*       type is fat32
*       start at 3MB
*       ends at 203MB
*       mountpoint = /boot [via menu option: assign mount point for a partition]
*       boot = True [via menu option: Mark/unmark a partition as bootable]
*       Wipe = True [via menu option: Mark/unmark a partition to be formatted]
```

##### Root partition

```
*     type is ext4
*     start at 206MB
*     ends: 100%
*     mountpoint = / [via menu option: assign mount point for a partition]
*     Wipe = True [via menu option: Mark/unmark a partition to be formatted]
```

***


#### Github/Git setup

> _Fedora_:  
> `sudo dnf install git`

> _Arch_:  
> `sudo pacman -S git`

>  * *Replace placeholders with your details*:

> `git config --global user.name "Your Full Name"`  
> `git config --global user.email "your.email@example.com"`

> `ssh-keygen -t ed25519 -C "your.email@example.com"`

>  * _Your private key will now be present within: ***~/.ssh/id_ed25519***_

>  * **Start your terminal and enter:**

>  `eval "$(ssh-agent -s)"'
>  'ssh-add ~/.ssh/id_ed25519`

>  * **Copy your public key to your clipboard:**

> `cat ~/.ssh/id_ed25519.pub`

>  * **Link to [github](https://github.com/)**
>
> 	1. Navigate to Settings > SSH and GPG Keys > New SSH Key
> 	2. Paste your public key.

>  * ** Test the SSH connection:**

> `ssh -T git@github.com`

>  Clone a repo to verify: 

> `git clone git@github.com:username/repository.git`

>  Make this persistent within your terminal:


***

#### **Connecting to the internet**

> * At the root prompt, run:
> 
> `systemctl restart iwd`  
> `iwctl`
> 
> * Inside iwctl:
> 
> `device list` (note your wireless device, e.g., wlan0)  
> `station wlan0 scan`  
> `station wlan0 get-networks`  
> `station wlan0 connect "<SSID>"` (enter passphrase if prompted)
> 
> * Exit iwctl, then:
> 
> `exit`  
> `ping -c 3 archlinux.org` (verify connection)

> During the arch install, I would recommend using [NetworkManager](https://wiki.archlinux.org/title/NetworkManager) for your network protocol.

***


