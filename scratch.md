   
##<red>**Purpose**</red>: alsa  
2017-12-26 20:10:21
~~~sh
http://www.nicknorton.net/?q=node/13
~~~

tags: <tag></tag>  

<hr>

   
##<red>**Purpose**</red>: install flux  
2017-09-23 02:24:56
~~~sh
sudo add-apt-repository ppa:nathan-renniewaldock/flux
sudo apt-get update
sudo apt-get install fluxgui
~~~

tags: <tag>#flux #install</tag>  

<hr>

   
##<red>**Purpose**</red>: Where to get free sound effects?  
2017-09-03 21:43:17

[https://freesound.org/browse/tags/beep/](https://freesound.org/browse/tags/beep/)

tags: <tag>sound mp3 wave ogg free</tag>  

<hr>

   
##<red>**Purpose**</red>: Findout aliases are set from which file in zsh  
2017-09-03 21:40:17
~~~sh
zsh -x > tmp/log 2>&1
~~~
Then you should press `ctrl+c` or type `exit`, to break the running zsh.

tags: <tag>zsh find alias variable set</tag>  

<hr>
   
##<red>**Purpose**</red>: Remove dangling objects from git  
2017-08-28 02:49:17
~~~sh
git filter-branch --index-filter 'git rm -r --cached --ignore-unmatch unwanted_folder' --prune-empty
git gc --aggressive --prune
~~~

tags: <tag>git gc prune fck remove dangling</tag>  

<hr>

   
##<red>**Purpose**</red>: Firefox session crash reporting problem  
2017-08-28 02:43:27
~~~sh
Disable session manager plugin and check privacy settings of firefox
~~~

tags: <tag>firefox session prevent</tag>  

<hr>

   
##<red>**Purpose**</red>: List all monospace fonts installed on a linux environment  
2017-08-13 23:27:22
~~~sh
fc-list :mono
~~~

tags: <tag>font list find mono all</tag>  

<hr>

   
##<red>**Purpose**</red>: With gnome-desktop-item-edit you can edit or create a new shortcut  
2017-08-13 11:02:00
~~~sh
gnome-desktop-item-edit ~/Desktop --create-new
~~~

tags: <tag>#icon #new #gnome #shortcut</tag>  

<hr>

   
##<red>**Purpose**</red>: Lists the current keybinding in ZSH 
2017-07-23 13:04:07
~~~sh
bindkey
~~~

tags: <tag>list keymap binding zsh keybinding map</tag>  


<hr>   
##<red>**Purpose**</red>: ZSH reference [card](http://www.bash2zsh.com/zsh_refcard/refcard.pdf)  
2017-07-23 11:59:33
~~~sh
http://www.bash2zsh.com/zsh_refcard/refcard.pdf
~~~

tags: <tag>zsh card cheetsheet</tag>  

<hr>   
##<red>**Purpose**</red>: See where package is installed  
2017-07-23 11:56:36
~~~sh
sudo dpkg -L note
~~~

tags: <tag>package installed folder</tag>  

<hr>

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
<hr>  
##<red>**Purpose**</red>: Traces what went wrong in an application  
2017-07-10 02:12:06
~~~sh
strace wifi-radar 2>&1|less
~~~
tags: <tag>trace debug troubleshoot</tag>  
<hr>  
##<red>**Purpose**</red>: Gives a rw-rw-rw- access to a file  
2017-07-10 02:13:42
~~~sh
sudo chmod 666 /var/log/wifi-radar.log

#or use [ugoa][-+=][rwxXst]
#
# - u : user        r : read
# - g : group       w : write
# - o : other       x : execute
# - a : all         X : execute/search only if the file is a 
#                       directory or already has execute permission for some user
#                   s : set user or group ID on execution
#                   t : restricted deletion flag or sticky bit

sudo chmod a+rw /var/log/wifi-radar.log
~~~
tags: <tag>chown chmod file mod change</tag>  
