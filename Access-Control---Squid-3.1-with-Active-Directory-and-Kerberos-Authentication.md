Atenção o visible hostname do squid, o netbios name do samba e os nomes registrados nos Browsers deverão ter sempre o mesmo nome, não pode ser IP, ou FQDN

ex:
`netbios name = Proxy` 

`visible_hostname Proxy`

Vou partir do princípio que o Active Directory (Windows Server 2008),CentOS 6, NTP, estão instalados corretamente

### Máquina do Proxy (CentOS 6)

Atualizar o sernet repositório do samba, editar o arquivo /etc/yum.repos.d/sernet-samba.repo , e colar o conteúdo abaixo:

File: [sernet-samba.repo](https://github.com/marcellosquillante/AccessControl/blob/master/sernet-samba.repo)

Depois limpar e recarregar o yum:

`yum clean all`

`yum check-update`


**Instalando pacotes, samba, squid, kerberos:**

`yum -y install krb5-workstation krb5-libs squid `

`yum -y install samba3 samba3-client samba3-debuginfo samba3-doc samba3-utils samba3-winbind`



**Editar o /etc/nsswitch.conf:**

`passwd:     files winbind`

`shadow:     files`

`group:      files winbind`

`hosts:      files winbind dns`



**Habilitar os pacotes no chkconfig:**

`chkconfig smb on`

`chkconfig squid on`



**Checar as permissões:**

`chmod 750 /var/lib/samba/winbindd_privileged/`

`chgrp squid /var/lib/samba/winbindd_privileged/`

`ls -la in /var/lib/samba/winbindd_privileged/`


a saída deverá ser essa: _srwxrwxrwx 1 root squid 0 Apr 16 15:04 pipe_




**Configurar o Kerberos, editar o /etc/krb5.conf e colar isso:**

File: [krb5.conf](https://github.com/marcellosquillante/AccessControl/blob/master/krb5.conf)


**Configurar o Samba, editar o /etc/samba/smb.conf e colar isso:**

File: [smb.conf](https://github.com/marcellosquillante/AccessControl/blob/master/smb.conf)


**Configurar o squid, editar o /etc/squid/squid.conf e colar isso:**

File: [squid.conf](https://github.com/marcellosquillante/AccessControl/blob/master/squid.conf)


### WINDOWS 2008 SERVER (Domain Controller)


Criar uma "OU" chamada ProxyLimits?. ( Obs: pode criar está OU em qualquer lugar )
OU=ProxyLimits


**Criar os seguintes grupos de velocidade ( Obs: os grupos deverão ter os mesmos nomes do que os abaixo relacionados):**

`BANDWIDTH_100K`

`BANDWIDTH_200K`

`BANDWIDTH_300K`

`BANDWIDTH_400K`

`BANDWIDTH_500K`

`BANDWIDTH_600K`

`BANDWIDTH_700K`

`BANDWIDTH_800K`

`BANDWIDTH_900K`

`BANDWIDTH_1000K`


Mover os usuários ou grupos para o seu grupo de velocidade


### Máquina do Proxy (CentOS 6) novamente

**Inicializar serviços:**

`service smb start`

`service squid start`


**Se quiser debugar o squid, faça isso:**

`service squid stop`

`squid -d2 -N`

`ctrl + C para finalizar`


**Verificar se tudo está funcionando e ingressar a máquina no domínio:**

`net ads join -U Administrator`


**Tenha certeza de que o squid possa ler o keytab file: use uma ACL, mude as permissões do arquivo ou mova a chave para um diferente keytab e mude o init script**

`kinit administrator@SEUDOMINIO.COM.BR`

`net ads keytab add HTTP -U administrator`

`chown -R squid:squid /etc/krb5.keytab`

`chmod g+r /etc/krb5.keytab`


**Você pode explorar as chaves no arquivo /etc/krb5.keytab:**

`klist -ke`


**Trabalhando com grupos**

Alteração do script de grupos para funcionar o trabalho com grupos do active directory

O arquivo fica localizado em /usr/lib/squid/wbinfo_group.pl

File: [wbinfo_group.pl](https://github.com/marcellosquillante/AccessControl/blob/master/wbinfo_group.pl)


**Script para regerar o keytab**

Criar o arquivo .sh

`vim /etc/squid/refresh_keytab.sh`

File: [refresh_keytab.sh](https://github.com/marcellosquillante/AccessControl/blob/master/refresh_keytab.sh)


**Mudar as permissões do arquivo**

`chmod a+x /etc/squid/refresh_keytab.sh`


**Editar cron**

`crontab -e`

**Inserir no cron a execução desse script, para 00:05 todo dia regerar o keytab, ou um horário que desejar**

`5 0 * * * /etc/squid/refresh_keytab.sh`

**Configurar seu squid no internet explorer ou outro navegador de sua preferência:**

host: proxy e a porta é 3128

**Inicializar o squid e os outros serviços**

`service smb start`

`service winbind start`

`service squid start`
