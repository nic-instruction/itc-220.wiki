   * Create an f1 micro with 50 GB of disk space (specify this on the OS page)
   * The server should be running Centos 7
   * Allow http and https traffic.

```
Sudo su to root
yum install phpmyadmin mysql httpd php mariadb-server
systemctl enable mariadb
systemctl enable httpd
systemctl start mariadb
systemctl start httpd

vim /etc/httpd/conf.d/phpMyAdmin.conf
(gonna have to write some sed lines for this)
sed -i 's/Require ip 127.0.0.1/Require all granted/' /etc/httpd/conf.d/phpMyAdmin.conf
sed -i 's/Allow from 127.0.0.1/Allow from All/' /etc/httpd/conf.d/phpMyAdmin.conf
sed -i '/Allow from ::1/d' /etc/httpd/conf.d/phpMyAdmin.conf
sed -i '/Require ip ::1/d' /etc/httpd/conf.d/phpMyAdmin.conf
mysqladmin -u root password 'password'

```

Note: most tutorials ask you to `vim  /etc/phpMyAdmin/config.inc.php` for login credentials, but the default is to leave them blank and set the mysql password manually.