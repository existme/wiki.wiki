# MacOsX fixes

## **osxfuse**: "mount_osxfuse: the OSXFUSE file system is not available (255)"

~~~bash
sudo kextunload -b com.apple.filesystems.smbfs
sudo kextutil /Library/Filesystems/osxfuse.fs/Contents/Extensions/10.12/osxfuse.kext
~~~

