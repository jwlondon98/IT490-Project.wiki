# Packages to Install:
- apache2
- php
- rabbitmq-server 
- curl 
- php-amqplib 
- git
- openssl
- zerotier (use command: curl -s https://install.zerotier.com/ | sudo bash)

# Server Setup:
## Clone this github repo

## Modify /etc/apache2/sites-enabled/000-default.conf
Apply the following changes:
- ServerName **[localhost ip]**
- ServerAdmin **[your email]**
- Document Root **[path to LibLibSite in git repo]**
- SSLEngine on
- SSLCertificateFile **/etc/ssl/certs/apache-selfsigned.crt**
- SSLCertificateKeyFile **/etc/ssl/private/apache-self-signed.key**
Make sure VirtualHost port is 443 for https.

## Modify /etc/apache/apache2.conf:
- Go to line 159 where the first **<Directory />** is
- Options **Indexes FollowSymLinks Includes ExecCGI**
- AllowOverride All
- Require all granted

## Setting up SSL:
[This link was used for help with setting up SSL](https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04)

# Running Apache:
- sudo service apache2 start
- go to https://localhost/index.php to view site with ssl connection