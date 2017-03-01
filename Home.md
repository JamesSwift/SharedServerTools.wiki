# SharedServerTools To Do List

The project is currently in the middle of development. Every commit leaves the project in a working state, but the initial setup script doesn't complete the full server setup yet. Here are the todo lists:

## Initial Setup Tasks:
* ~~check running as root~~
* ~~apt update and upgrade~~
* ~~create user account with sudo access~~
* ~~change root password?~~
* ~~disable root ssh login~~
* ~reset root authorised_keys (to remove any left by VPS setup)~
* Find out IP and gateway (V4 & V6) and write to /etc/network/interfaces
* ~~setup hostname and host file~~
* ~~install software~~
* ~~install certbot~~
* ~~setup fail2ban sshd ban (/etc/fail2ban/jail.local)~~
* ~~setup nginx~~
* ~~setup php~~
* ~~get server certificate from certbot~~
* find out root email address and store
* setup exim4 
* setup exim4 to allow email forwarder aliases (folder /etc/etc/exim4/virtual)
* setup exim dkim
* setup backup scripts (make directories)
* reboot

## Domain Management additions:
* setup exim dkim
* setup exim email forwarder file in folder /etc/etc/exim4/virtual
* add to exim other_hostnames in /etc/exim4/update-exim4.conf.conf
