#tmux

## Installation
### Cygwin installation
- Install using `apt-cyg`

    `apt-cyg install tmux`
    
- Install from source

    Based on the document found [here][tmux_cygwin_setup]:
    
    <note></note>**Note for installing libevent:**
     
    - `curl -L -O https://github.com/downloads/libevent/libevent/libevent-2.0.21-stable.tar.gz`
    - `tar zxf libevent-2.0.21-stable.tar.gz`
    - cd libevent-2.0.21-stable
    - `./configure --prefix=/usr`
    - `make && make install`

 
 
 
 
 
 
[tmux_cygwin_setup]:https://gist.github.com/zlalanne/8188248