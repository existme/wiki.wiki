# Boot problems

## list all devices

~~~bash
lsusb -v
~~~
## list all input devices

~~~bash
xinput
~~~

## List boot log

~~~bash
cat /var/log/dmesg
~~~

## How to enable boot messages to be printed on screen during boot up?
~~~bash
sudo vim /etc/default/grub
~~~

In `GRUB_CMDLINE_LINUX_DEFAULT` section remove `quiet` and `splash` from options, then run:

~~~bash
sudo update-grub
~~~

