# cs42_ft_onion
The goal of this project is to create a webpage and make it accessible from the Tor network by creating a hidden service. Nginx is used to set up the web server.

This project was made with an Ubuntu virtual machine. The virtual machine was created with vagrant. To add security to the web server, ssh port was changed from 22 to 4242, and double authentication was added.

- [index.html](index.html) is the main page. Located in '/var/www/html'.
- [nginx.conf](nginx.conf) is nginx configuration file. Located in '/etc/nginx/'.
- [sshd_config](sshd_config) is ssh configuration file. Located in '/etc/ssh/'.
- [torrc](torrc) is tor configuration file. Located in '/etc/tor/'.
- [Vagrantfile](Vagrantfile) is the configuration file of the vagrant virtual machine.