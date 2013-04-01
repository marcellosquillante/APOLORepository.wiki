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

**Editar o arquivo /var/www/html/mysar/etc/mysar.apache Mude-o para**

`Alias /mysar /var/www/html/mysar/www`

**Criar um link para o httpd conf**

`ln -s /var/www/html/mysar/etc/mysar.apache /etc/httpd/conf.d/mysar.conf`

**Reiniciar o servidor apache**

`service httpd restart`

**Acessar com o seguinte endereço**

`http://localhost/mysar`

**Dê permissão de acesso no servidor mysql para o mysar**

`grant all privileges on mysar.* to 'mysar'@'proxy.seudominio.com.br' identified by 'suaSenha';`

**baixar o mysar.sql**

File: [mysar.sql](https://github.com/marcellosquillante/AccessControl/blob/master/mysar.sql)

**Agora execute source mysar.sql para importar o sql**

`source mysar.sql`

**Após isso podemos configurar o config.ini**

`cp /var/www/html/mysar/etc/config.ini.example /var/www/html/mysar/etc/config.ini`

`vim /var/www/html/mysar/etc/config.ini`

`dbUser = mysar`

`dbPass = SUASENHA`

`dbHost = IPDOBANCO`

`dbName = mysar`

Podemos configurar o diretório /var/www/html/mysar/smarty-tmp para ser escrito pelo processo do servidor web. Isso pode ser feito executando o seguinte, como root

`chown apache /var/www/html/mysar/smarty-tmp`

`chmod o+rwx /var/www/html/mysar/smarty-tmp`

`rm -rf /var/www/html/mysar/www/install`

Criar um novo arquivo /var/www/html/mysar/etc/mysar.cron

`rm -f /var/www/html/mysar/etc/mysar.cron`

`vim /var/www/html/mysar/etc/mysar.cron`

File: [mysar.cron](https://github.com/marcellosquillante/AccessControl/blob/master/mysar.cron)

**Instalar o pacote vixie-cron(é usado por crontab - cron.d) e faça o link**

`yum install vixie-cron`

`ln -s /var/www/html/mysar/etc/mysar.cron /etc/cron.d/mysar`

`/etc/init.d/crond start`

**Acesse o sistema através do link _[http://localhost/mysar/](http://localhost/mysar/)_**