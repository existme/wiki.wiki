# Other unix commands

## timedatectl
For checking the current timezone, issue:
```bash
timedatectl
```

For listing all available timezones, issue: (for Sweden it is Europe/Berlin)
```bash
timedatectl list-timezones
```

To set the timezone, issue:
```bash
timedatectl set-timezone "Europe/Berlin"
```

## How to Find Out List of All Open Ports in Linux

### netstat
To list all open ports or currently running ports including TCP and UDP in Linux, we will use netstat:

```bash
netstat -lntu
```

Where:

- **-l** – prints only listening sockets
- **-n** – shows port number
- **-t** – enables listing of tcp ports
- **-u** – enables listing of udp ports

You can also use ss command, a well known useful utility for examining sockets in a Linux system.

 ```bash
ss -lntu
 ```

To show all the listening ports, issue:
```bash
netstat -nat | grep LISTEN
```

### iptraf
You can also use `iptraf` to show live networking traffic on the available
 network interfaces.

### Listing the default ports:

```bash
less /etc/services

grep -w 80 /etc/services
```
Well known ports in unix:

```bash
21: FTP Server
22: SSH Server (remote login)
25: SMTP (mail server)
53: Domain Name System (Bind 9 server)
80: World Wide Web (HTTPD server)
110: POP3 mail server
143: IMAP mail server
443: HTTP over Transport Layer Security/Secure Sockets Layer (HTTPDS server)
445: microsoft-ds, Server Message Block over TCP
```

