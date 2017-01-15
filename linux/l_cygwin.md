# Cygwin


## How to format a dos path to a unix path on cygwin command line

The easiest way is issuing:
~~~bash
cd 'C:\windows\path'
~~~

In bash scripts you can use:
~~~bash
ls `cygpath -m "C:\Users\exist\.IntelliJIdea2016.3"`

or

BAR := /cygdrive/c/foo/bar
WIN_BAR := $(shell cygpath -w ${BAR})
~~~

### Converting linux path to windows path
Issue the following command:
~~~bash
cygpath -w /cygdrive/c/Users/exist/AppData/Local/Android/sdk/tools
~~~

## Setting up development tools on cygwin
~~~bash
setup-x86_64.exe -q -P wget -P gcc-g++ -P make -P diffutils -P libmpfr-devel -P libgmp-devel -P libmpc-devel
~~~


