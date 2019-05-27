Welcome to the mywebsite wiki!

# install on server
## choose a server 
google cloud, compute engine, VM instances
## choose a Linux
Ubuntu 18.04 
## install PHP
7.2.17
## install Apache HTTP Server
Apache2
## install composer
## install Laravel
need install zip(php7.2-zip) and unzip(php7.2-unzip) first
need install mbstring(php7.2-mbstring) and dom(php7.2-dom) first
## setup Apache
/etc/apache2/site_available/000-default.conf, edit DocumentRoot
/etc/apache2/apache2.conf, add <Directory>
## set directory access permit
storage
bootstrap/cache
## install mysql
download *.deb file
sudo dpkg -i *.deb 
sudo apt update
sudo apt install mysql-server
set root password
## ?
npm install
## enable mod_rewrite on apache
sudo a2enmod rewrite
sudo service apache2 restart