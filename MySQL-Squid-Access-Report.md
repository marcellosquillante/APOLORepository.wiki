_**Instalar o MySQL Squid Access Report no Centos 6**_

### Instalar o servidor apache

`yum install httpd -y`

### Instalar o PHP 5.3 e seus outros pacotes

**Atualizar o repositório yum e instalar o php**

`yum install php php-mysql`

**Baixar, instalar o MySAR e reiniciar o apache**

`wget http://sourceforge.net/projects/mysar/files/latest/download`

`cd ~/downloads`

`cd squid/`

`tar -xvzf mysar-2.1.4.tar.gz -C /var/www/html/`

`service httpd start`