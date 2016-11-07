#  Install postfix and mailutils

~~~bash
sudo apt-get install postfix mailutils
~~~

#  Setup relay
Since smtp port is blocked by isp you should use smart relays, in this
case we use gmx.com as relay.
~~~bash
#!/bin/zsh

host="mail.gmx.com"
user="yourmail@gmx.com"
pass="yourpassword"
port="587"

sudo postconf -e "relayhost = [$host]:$port"
sudo postconf -e "smtp_sasl_auth_enable = yes"
sudo postconf -e "smtp_sasl_security_options = noanonymous"
sudo postconf -e "sender_canonical_maps = hash:/etc/postfix/sender_canonical"
sudo postconf -e "smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd"
sudo su -c "echo 'login $user' > /etc/postfix/sender_canonical"
sudo su -c "echo 'www-data          $user' >> /etc/postfix/sender_canonical"
sudo su -c "echo 'root              $user' >> /etc/postfix/sender_canonical"
sudo su -c "echo 'pi                $user' >> /etc/postfix/sender_canonical"
sudo su -c "echo 'pi@raspberrypi    $user' >> /etc/postfix/sender_canonical"
sudo chown root:root /etc/postfix/sender_canonical
sudo chmod 0600 /etc/postfix/sender_canonical
sudo postmap /etc/postfix/sender_canonical
sudo su -c "echo '[mail.gmx.com]:587 $user:$pass' > /etc/postfix/sasl_passwd"
sudo chown root:root /etc/postfix/sasl_passwd
sudo chmod 0600 /etc/postfix/sasl_passwd
sudo postmap /etc/postfix/sasl_passwd

sudo service postfix restart

~~~

# Setup forwarding
To forward your mails to your mailbox (for example to your gmail account)
first edit <ic>aliases</ic> file and then run  <ic>newaliases</ic>:

~~~bash
sudo vim /etc/aliases
sudo newaliases
~~~

