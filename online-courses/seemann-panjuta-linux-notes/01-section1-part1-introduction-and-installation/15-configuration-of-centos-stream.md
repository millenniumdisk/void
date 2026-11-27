Date: August 29, 2026
Status: Completed

sudo means we want additional privileges

dnf is a program used to update our system and install additional software

update centos stream
```bash
sudo dnf update
```

type y then press enter

reboot afterwards

```bash
sudo dnf install epel-release
```

installing epel-release will allow us to add additional packages or software that it can access and install easily after that

do another `sudo dnf update`

install additional tools

one line command
```bash
sudo dnf install gcc kernel-devel kernel-headers make bzip2 perl
```

in virtualbox, click install guest additions cd image

a dialog box will ask to run what's inside the cd

click yes

if it doesn't work

go to file browser

go to cd

type sudo in terminal

drag the file VBoxLinuxAdditions.run to terminal

press enter

clipboard is shared should be bidirectional

set drag and drop to bidirectional

set shared folder