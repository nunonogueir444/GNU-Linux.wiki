- Install apache: `sudo apt install apache2 apache2-utils`

- Check the status of running apache2 service: `sudo systemctl status apache2`

- Check full status of the apache server: `sudo apache2ctl fullstatus` <br/>
(if you are running a serve without www-brower you need to install a text based browser: `sudo apt install lynx`)

- Install MariaDB server: `sudo apt install mariadb-server mariadb-client`

- Check the status of the database server: `sudo systemctl status mariadb`

- Assign a root password for the DB server: `sudo mysql_secure_installation`

- Install required package for PHP: `sudo apt install -y php php-mysql libapache2-mod-php php-xml`

- It might not be there by default, enable the apache module: `sudo a2enmod php7.4`

- Test your LAMP stack, create a PHP script in `/var/www/html/info.php` like: `<?php phpinfo(); ?>` <br/>
Open web browser, have a look if service is installed properly or not: `IP_ADDRESS/info.php`

- Make sure that apache2 service start running on boot: `sudo systemctl enable apache2` <br/>
- Make sure that MariaDB service start running on boot: `sudo systemctl enable mariadb`

- Install PHPMyAdmin: `sudo apt install phpmyadmin` <br/>
(chose yes to configure the database)

- Restart Apache service: `sudo systemctl restart apache2`

credits: https://unixcop.com/how-to-configure-lamp-with-debian-11/
