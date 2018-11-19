## Base setup

* Windows-10 64bit
* Install `VirtualBox-5.2.22-126460-Win`
* Add the `Oracle_VM_VirtualBox_Extension_Pack-5.2.22`
* *Need to enable Intel-VT in the BIOS to allow 64 guest install*
* Choose "manual" mode rather than guided
* Create a new disk with 64GB of space (no pre-allocation necessary)
* Use Ubuntu image [ubuntu-18.04.1-desktop-amd64](http://releases.ubuntu.com/18.04/) (verify the shasums)
* Select "minimal install" rather than the full desktop
* upgrade to latest (`apt update + upgrade`)

## Install "Guest Additions"

[reference](https://www.tecmint.com/install-virtualbox-guest-additions-in-ubuntu/)

* `sudo apt install build-essential dkms linux-headers-$(uname -r)`
* Devices --> Insert Guest Additions CD Image...
* reboot after install
* Devices --> Shared Clipboard --> Bidirectional

## Add a less aggressive theme (for the eyes)

```
sudo apt-add-repository ppa:tista/adapta
sudo apt-get update
sudo apt-get install -y adapta-gtk-theme adapta-backgrounds
sudo apt-get install -y gnome-tweak-tool
gnome-tweaks
```
## ROS

Follow [ROS Melodic Installation on Ubuntu](http://wiki.ros.org/melodic/Installation/Ubuntu)

## Utilities
```
sudo apt install git htop
sudo apt install emacs-nox elpa-zenburn-theme
# Add to .emacs
(load-theme 'zenburn t)
```
