## Manufacturer info
[tinker board S landing page](https://www.asus.com/Single-Board-Computer/Tinker-Board-S)

[tinker board S community](https://www.asus.com/Single-Board-Computer/Tinker-Board-S/#tinker-board-community)

[Tinker Board S User Manual](https://dlcdnets.asus.com/pub/ASUS/mb/Embedded_IPC/TinkerBoard_S/E13446_Tinker_Board_S_UM_WEB.pdf)

## Other source of information
[UK **tinker**board wiki ](https://tinkerboarding.co.uk/wiki/index.php/Main_Page)

## Images

[UK wiki with links to TinkerOS Debian downloads](https://tinkerboarding.co.uk/wiki/index.php/TinkerOS)

[Armbian for Tinkerboard / S](https://www.armbian.com/tinkerboard/)

## Initial setup

### SD card boot

[Armbian Getting Started](https://docs.armbian.com/User-Guide_Getting-Started/)

* Download the Armbian Stretch (non desktop) image with kernel 4.14.y
* Flash the image on SD card using Etcher
* Set the board jumpers to "maskroom" mode (--> [start with uboot on SD card](https://tinkerboarding.co.uk/wiki/images/b/be/Booting_flow_XXXXXX.png))
* Insert SD card in board slot
* Connect Ethernet cable (no keyboard/mouse nor monitor)
* Power the board
* Identify the board IP (from the router)
* ssh to the board as root (password 1234)
* Follow instructions to change password and create regular user

At this point, the Tinkerboard is ready to be used, but it is preferable to have the OS on the eMMC. 

### Install OS on eMMC

The instructions to [install to eMMC](https://docs.armbian.com/User-Guide_Getting-Started/#how-to-install-to-emmc-nand-sata-usb) do not work (eMMC not recognize, probably because of the maskroom jumper mode).

So we follow the instruction using the [UMS mode](https://tinkerboarding.co.uk/wiki/index.php/Setup#What_is_UMS_mode). I believe that the stock Asus uboot does not offer this mode (but unverified since I first tried the SD card method), meaning that the SD card step is necessary.

* Leave the jumper in maskroom mode
* Connect the board to your PC using the micro-USB port (use a good cable since the board is also getting power from the PC USB port in this case)
* The board start uboot and exposes the eMMC as a disk to the PC
* Flash the Armbian image (using Etcher) to the eMMC
* Disconnect the board once the image is verified
* Change the jumper to "parking" mode
* Remove the SD-card (just to make sure we are not booting out of it)
* Connect the Ethernet cable to the board
* Power up the board
* Repeat the steps from the previous section to ssh and change the password

At this point, the board is functional and working with the eMMC.

### Initial configuration

* Update the system
```
sudo apt-get update
sudo apt-get upgrade
```
* Set timezone with ` sudo armbian-config`
* Setup a fixed IP using `nmcli`
* Setup wireless with `nmtui-connect` (and also configure a fixed IP)
* Check wireless, configure your ssh keys, remove ethernet cable, reboot

### Format SC-card for extra disk space

* Insert the SD-card
* Identify the right block device with `lsblk`
* Create one single partition on the SD card
  * use parted: `sudo parted /dev/mmcblk0` (make sure that you are not formatting the wrong disk!)
  * create partition table: `mklabel msdos`
  * create a single big partition: `mkpart primary ext4 1MiB 100%`
* Format the partition: `sudo mkfs.ext4 -L data /dev/mmcblk0p`
* Mount the sdcard
  * Create mount point: `sudo mkdir /sdcard`
  * Edit `/etc/fstab` (as root) and add the line:
```
LABEL=data /sdcard ext4 defaults 1 2
```
  * Mount the SD-card: `sudo mount -av`
  * Correct the permissions: `sudo chown -R krobot:krobot /sdcard/.`

### Install extra packages

```
sudo apt install tmux byobu
```

## Scripts

### Print CPU/GPU temperatures

```
#!/bin/bash                                                                                                             
zones=("zone0" "zone1")

for z in ${zones[@]}; do                                                                                                    
  mcelcius=`cat /sys/class/thermal/thermal_${z}/temp`                                                                     
  printf "temp_${z}=%.1f\n" $(echo "scale=3;${mcelcius}/1000" | bc)
done
printf "\n"
```

## Advantages compared to Pi-3

* Onboard 16GB eMMC
* Gigabit Ethernet
