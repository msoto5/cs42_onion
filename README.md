# cs42_ft_onion
The goal of this project is to create a webpage and make it accessible from the Tor network by creating a hidden service. Nginx is used to set up the web server.

## Getting started
This project was made with an Ubuntu virtual machine. Although this can also be done with your own server.

### Installing Ubuntu virtual machine
You can easily create a virtual machine with **vagrant** following the following steps:
1. [Install VirtualBox](https://www.virtualbox.org/wiki/Downloads) in your machine
2. [Install vagrant](https://www.vagrantup.com/downloads)
3. In the directory where you have clone this repository, create and boot the virtual machine (the Vagrantfile is already provided):
```bash
vagrant up
```
4. Access virtual machine's ssh with:
```bash
vagrant ssh
```
5. Once connected, install tor and nginx:
```bash
sudo apt-get update
sudo apt-get install -y nginx tor
```
6. Modify tor's file configuration (/etc/tor/torrc) by adding at the end:
```
HiddenServiceDir /var/lib/tor/hidden_service/
HiddenServicePort 80 127.0.0.1:8080
```
Tor's file configuration can be modified with:
```bash
cd /etc/tor
sudo nano torrc
```

7. Create the HiddenServiceDirectory and give it appropriate permissions by running the following commands:
```bash
mkdir /var/lib/tor/hidden_service/ 
chown debian-tor:debian-tor /var/lib/tor/hidden_service/ 
chmod 0700 /var/lib/tor/hidden_service/
```

