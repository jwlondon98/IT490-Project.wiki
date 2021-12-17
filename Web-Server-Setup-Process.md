# Packages to Install:
- apache2
- php
- rabbitmq-server 
- curl 
- php-amqplib 
- git
- openssl
- zerotier (use command: curl -s https://install.zerotier.com/ | sudo bash)

# Server Setup
## Clone this github repo

## Modify /etc/apache2/sites-enabled/000-default.conf
Apply the following changes:
- ServerName **[localhost ip]**
- ServerAdmin **[your email]**
- Document Root **[path to LibLibSite in git repo]**
- SSLEngine on
- SSLCertificateFile **/etc/ssl/certs/apache-selfsigned.crt**
- SSLCertificateKeyFile **/etc/ssl/private/apache-self-signed.key**

