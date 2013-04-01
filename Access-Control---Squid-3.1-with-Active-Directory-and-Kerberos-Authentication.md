Warning:  The visible hostname of squid, the netbios name of samba and the registered names in Browsers must be have always the same name, cannot be IP, or FQDN

ex:
`netbios name = Proxy` 

`visible_hostname Proxy`

I will assume that Active Directory (Windows Server 2008), CentOS 6, NTP, are correctly installed.

### Proxy Machine (CentOS 6)

Update the sernet samba repository, and edit file /etc/yum.repos.d/sernet-samba.repo , and past content below

File: [sernet-samba.repo]
(https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/sernet-samba.repo)

Clean and reload yum

`yum clean all`

`yum check-update`


**Installing packages, samba, squid, kerberos**

`yum -y install krb5-workstation krb5-libs squid `

`yum -y install samba3 samba3-client samba3-debuginfo samba3-doc samba3-utils samba3-winbind`



**Edit /etc/nsswitch.conf**

`passwd:     files winbind`

`shadow:     files`

`group:      files winbind`

`hosts:      files winbind dns`



**Enable chkconfig packages**

`chkconfig smb on`

`chkconfig squid on`



**Check permissions**

`chmod 750 /var/lib/samba/winbindd_privileged/`

`chgrp squid /var/lib/samba/winbindd_privileged/`

`ls -la in /var/lib/samba/winbindd_privileged/`


the output must be this : _srwxrwxrwx 1 root squid 0 Apr 16 15:04 pipe_



**Configuring Kerberos, edit /etc/krb5.conf and past this**

File: [krb5.conf](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/krb5.conf)


**Configuring Samba, edit /etc/samba/smb.conf and past this**

File: [smb.conf](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/smb.conf)


**Configuring squid, edit /etc/squid/squid.conf and past this**

File: [squid.conf](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/squid.conf)


### WINDOWS 2008 SERVER (Domain Controller)


Create an "OU" named ProxyLimits?. ( Obs: can create this OU in anywhere)
OU=ProxyLimits


**Create the bandwidth groups ( Obs: these groups must have the same names that following below)**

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

Move the users and groups for your bandwidth group

### Proxy Machine (CentOS 6) again

**Initialize services**

`service smb start`

`service squid start`


**If you want debugging squid, make this**

`service squid stop`

`squid -d2 -N`

`ctrl + C for stop`


**To verify if all are working and get into domain machine**

`net ads join -U Administrator`


**Be sure that squid can read the keytab file: use an ACL, and change permissions from file or move the key for a different keytab and change init script**

`kinit administrator@YOURDOMAIN.COM.BR`

`net ads keytab add HTTP -U administrator`

`chown -R squid:squid /etc/krb5.keytab`

`chmod g+r /etc/krb5.keytab`


**You can explore the file keys: /etc/krb5.keytab**

`klist -ke`


**Working with groups**

Edition from script of groups to work with active directory groups

The file is found in /usr/lib/squid/wbinfo_group.pl

File: [wbinfo_group.pl](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/wbinfo_group.pl)


**Script for re-generate keytab**

Create .sh file

`vim /etc/squid/refresh_keytab.sh`

File: [refresh_keytab.sh](https://github.com/marcellosquillante/APOLORepository/blob/master/AccessControl/refresh_keytab.sh)


**Change file permission**

`chmod a+x /etc/squid/refresh_keytab.sh`


**Edit cron**

`crontab -e`

**Insert into cron an execution script, for at 00:05 o´clock all day to generate keytab, or an hour what you want**

`5 0 * * * /etc/squid/refresh_keytab.sh`

**Configuring your squid in internet explorer or another browser on you preference**

host: proxy and door is 3128

**Initialize squid and the others services**

`service smb start`

`service winbind start`

`service squid start`