# USB tools for windows
- [RMPrepUSB](http://www.rmprepusb.com/documents/rmprepusb-beta-versions) 

![RMPREPUSB](img/rmprepusb.png)

- For linux use [Etcher](https://etcher.io/)
- Download []Linux Mint](https://www.linuxmint.com/download.php)
- Make usb persistence [see link](http://tuxtweaks.com/2014/03/create-linux-mint-persistent-live-usb/)

# Recovering GRUB after installing Windows
## Method 1

- Boot from the live CD or live USB
- Find where linux is installed
~~~bash
sudo fdisk -l
⋯ ⋯ ⋯

Disk /dev/sda: 238.5 GiB, 256060514304 bytes, 500118192 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: dos
Disk identifier: 0x0f901dd1

Device     Boot     Start       End   Sectors  Size Id Type
/dev/sda1  *         2048    718847    716800  350M  7 HPFS/NTFS/exFAT
/dev/sda2          718848 367720447 367001600  175G  7 HPFS/NTFS/exFAT
/dev/sda3       367720448 368642047    921600  450M 27 Hidden NTFS WinRE
/dev/sda4       368642048 500113407 131471360 62.7G 83 Linux

# If you aren't sure, run
df -Th
~~~
- Mount the root of the installed Ubuntu at `/mnt`
~~~bash
sudo mount /dev/sda4 /mnt  #Replace sda2 with your partition number
for i in /sys /proc /run /dev; do sudo mount --bind "$i" "/mnt$i"; done
sudo chroot /mnt
~~~
- Depending on your situation, you might have to reinstall grub:
~~~bash
grub-install /dev/sda
update-grub # In order to find and add windows to grub menu.
~~~
- If everything worked without errors, then you're all set:
~~~bash
exit
sudo reboot
~~~

## Method 2
After booting with live usb/cd, run following command in terminal:
~~~bash
sudo add-apt-repository ppa:yannubuntu/boot-repair && sudo apt-get update
sudo apt-get install -y boot-repair && boot-repair
~~~
Use Recomended Repair.

![Boot Repair](img/bootrepair.png)
