_**Install MySQL Squid Access Report on Centos 6**_

### Install server apache

`yum install httpd -y`

### Install PHP 5.3 and others packages

**Update yum repository and install php**

`yum install php php-mysql`

**Download, Install MySAR and restart apache**

`wget http://sourceforge.net/projects/mysar/files/latest/download`

`cd ~/downloads`

`cd squid/`

`tar -xvzf mysar-2.1.4.tar.gz -C /var/www/html/`

`service httpd start`

**Edit file /var/www/html/mysar/etc/mysar.apache and change it for**

`Alias /mysar /var/www/html/mysar/www`

**Create a link for httpd conf**

`ln -s /var/www/html/mysar/etc/mysar.apache /etc/httpd/conf.d/mysar.conf`

**Restart server apache**

`service httpd restart`

**To access application, click on follow address**

`http://localhost/mysar`

**Grant privileges in mysql server to mysar**

`grant all privileges on mysar.* to 'mysar'@'proxy.seudominio.com.br' identified by 'suaSenha';`

**Download file mysar.sql**

File: [mysar.sql](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/mysar.sql)

**Now execute the source mysar.sql for sql import**

`source mysar.sql`

**After this, we can configure the config.ini**

`cp /var/www/html/mysar/etc/config.ini.example /var/www/html/mysar/etc/config.ini`

`vim /var/www/html/mysar/etc/config.ini`

`dbUser = mysar`

`dbPass = YOURPASS`

`dbHost = DATABASEIPADDRESS`

`dbName = mysar`

**We can configure the directory /var/www/html/mysar/smarty-tmp to be write for process from server web. This can be done, executing the following command, as root**

`chown apache /var/www/html/mysar/smarty-tmp`

`chmod o+rwx /var/www/html/mysar/smarty-tmp`

`rm -rf /var/www/html/mysar/www/install`

Create a new file /var/www/html/mysar/etc/mysar.cron

`rm -f /var/www/html/mysar/etc/mysar.cron`

`vim /var/www/html/mysar/etc/mysar.cron`

File: [mysar.cron](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/mysar.cron)

**Install the package vixie-cron(é usado por crontab - cron.d) and make link**

`yum install vixie-cron`

`ln -s /var/www/html/mysar/etc/mysar.cron /etc/cron.d/mysar`

`/etc/init.d/crond start`

**Access the system through link _[http://localhost/mysar/](http://localhost/mysar/)_**