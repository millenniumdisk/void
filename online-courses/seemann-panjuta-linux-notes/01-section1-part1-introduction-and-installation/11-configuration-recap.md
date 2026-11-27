Date: August 28, 2026
Status: Completed

For your convenience: Configuration Recap
1.) Update your system
sudo apt update

sudo apt full-upgrade

If new updates were installed (in particular regarding the kernel) → Restart your virtual machine 🔛

2.) Install additional software (which will allow the installation of useful drivers)
sudo apt install build-essential linux-headers-generic dkms

3.) Install the Guest Additions
In VirtualBox menu bar: Devices > Insert Guest Additions CD Image…

Execute VBoxLinuxAdditions.run

Restart your virtual machine 🔛