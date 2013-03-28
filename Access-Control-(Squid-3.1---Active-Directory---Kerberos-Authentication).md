## Access Control (Squid 3.1 - Active Directory - Kerberos Authentication)
Atenção o visible hostname do squid, o netbios name do samba e os nomes registrados nos Browsers deverão ter sempre o mesmo nome, não pode ser IP, ou FQDN

ex:
netbios name = Proxy
visible_hostname Proxy

Vou partir do princípio que o Active Directory (Windows Server 2008),CentOS 6, NTP, estão instalados corretamente