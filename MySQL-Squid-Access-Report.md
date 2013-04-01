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

**Criar mysar.sql**

`vim mysar.sql`

File: [mysar.sql](https://github.com/marcellosquillante/AccessControl/blob/master/mysar.sql)