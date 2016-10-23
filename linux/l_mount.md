# Mount

## Mounting sshfs

Install sshfs:
~~~bash
sudo apt-get install sshfs
~~~

Add the <ic>id_rsa.pub</ic> of the desired user to the <ic>authorized_keys</ic> file
on the remote machine, then issue the following command to mount the drive:

~~~shell
sudo sshfs -o allow_other root@192.168.0.50:/ /media/pi/WD
~~~

To add the mount permanently first edit <ic>/etc/fstab</ic>:
~~~shell
sudo vim /etc/fstab
~~~

Scroll to the bottom of the file and add the following entry:
~~~shell
sshfs#root@192.168.0.50:/ /media/pi/WD

#or more completely:

sshfs#root@192.168.0.50:/DataVolume/shares/WD /media/pi/WD fuse _netdev,user,idmap=user,default_permissions,uid=vagrant,gid=pi,allow_other 0 0
~~~

# Mount Problems

## blkid
To find about the attached usb devices, use <ic>sudo blkid</ic>.

~~~bash
→ sudo blkid
/dev/mmcblk0: PTUUID="0008127d" PTTYPE="dos"
/dev/mmcblk0p1: LABEL="RECOVERY" UUID="3566-6232" TYPE="vfat" PARTUUID="0008487d-01"
/dev/mmcblk0p5: LABEL="SETTINGS" UUID="d0c05c66-e637-bcaa-a79a-a77fbcf8571b" TYPE="ext4" PARTUUID="0008127d-05"
/dev/mmcblk0p6: SEC_TYPE="msdos" LABEL="boot" UUID="05D7-D812" TYPE="vfat" PARTUUID="0008127d-06"
/dev/mmcblk0p7: LABEL="root0" UUID="31dcc2c5-09de-443c-9933-77fccec22df0" TYPE="ext4" PARTUUID="0008127d-07"
/dev/sdb1: LABEL="My Book" UUID="F26343B34543759F" TYPE="ntfs" PARTUUID="00064122-01"
~~~







