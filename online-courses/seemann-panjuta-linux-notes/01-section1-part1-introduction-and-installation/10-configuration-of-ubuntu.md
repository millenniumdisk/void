Date: August 28, 2026
Status: Completed

we need to update ubuntu first

we want to install drivers but we need to compile them first

ubuntu uses apt

sudo is we want additional privileges

apt is for managing software in ubuntu

update ubuntu

see what updates are available and get them
```bash
sudo apt update
```

do full upgrade on ubuntu
```bash
sudo apt full-upgrade
```

do a resetart if there are updates

clear terminal
```bash
clear
```

we want to install so install is used and the name of what we want to install area build-essential, linux-headers-generic and dkms
```bash
sudo apt install build-essential linux-headers-generic dkms
```

just type y and enter if something is to be installed

in virtual box, click devices

click insert guest additions cd image

cd icon will appear. click it and a foloder containing VBoxLinuxAdditions.run will appear

type sudo in terminal and drag the file to terminal

then run it in terminal

type yes

restart ubuntu after installation

```bash
sudo apt update
sudo apt full-upgrade
clear
sudo apt install build-essential linux-headers-generic dkms
```

dynamic kernel module support (dkms)

drivers are not in binary form but in source code, so we need tools to turn them into executable drivers by compiling them

restarts ubuntu
```bash
sudo reboot`
```

in devices drag and drop feature can be tried in bidirectional but it might result in error

in devices, shared clipboard is set to bidirectional for copying texts

in devices, shared folders allows folders to be accessed

set folder to make permanent and auto mount
