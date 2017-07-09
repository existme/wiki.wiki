## **Purpose**: Amplifies the volume
2017-07-09 22:33:28
~~~bash
pactl --set-sink-volume 0 200%
<br>
~~~
<br>
tags: volume
<hr>  
##<red>**Purpose**</red>: Updates the default system brower
2017-07-09 22:54:33
~~~bash
sudo update-alternatives --config www-browser
sudo update-alternatives --config gnome-www-browser
sudo update-alternatives --config x-www-browser
sudo update-alternatives --config infobrowser
~~~
tags: <tag>default browser</tag>  
<hr>  
##<red>**Purpose**</red>: Gets input from the user and stores it in a variable  
2017-07-09 23:02:44
~~~sh
SNIPPET=$(whiptail --inputbox 'Do you want to modify this snippet?' 8 48 "$SNIPPET" --title 'Create a snippet:' 3>&1 1>&2 2>&3)
~~~
tags: <tag>userinput textbox whiptail dialog</tag>  
<hr>  
##<red>**Purpose**</red>: Search unix repos for a specific file.  
2017-07-09 23:18:54
~~~sh
apt-file find "newt"
dpkg -S /bin/newt
apt search newt
~~~
tags: <tag>apt apt-get search dpkg find deb</tag>  
<hr>  
##<red>**Purpose**:</red> Make alt+shift to toggle to the specified keyboard layouts  
2017-07-09 23:24:33
~~~sh
exec "setxkbmap -layout us,ir -option grp:alt_shift_toggle"
~~~
tags: <tag>toggle keyboard layout language</tag>  
