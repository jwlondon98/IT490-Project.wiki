# Packages
* sudo apt-get install apache2
* sudo apt-get install php
* sudo apt-get install rabbitmq-server
* sudo apt-get install curl
* curl -s https://install.zerotier.com/ | sudo bash
* sudo apt-get install openssl -y

# Apache Server Configuration 
## Copy the following to the bottom of /etc/apache2/apache2.conf 
<Directory /home/ubuntu/IT490-Project/LibLibSite>
        Options Indexes FollowSymLinks
        AllowOverride None
        Require all granted
</Directory>
