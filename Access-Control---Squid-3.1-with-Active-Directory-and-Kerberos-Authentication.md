Atenção o visible hostname do squid, o netbios name do samba e os nomes registrados nos Browsers deverão ter sempre o mesmo nome, não pode ser IP, ou FQDN

ex:
`netbios name = Proxy` 

`visible_hostname Proxy`

Vou partir do princípio que o Active Directory (Windows Server 2008),CentOS 6, NTP, estão instalados corretamente

### Máquina do Proxy (CentOS 6)

Atualizar o sernet repositório do samba, editar o arquivo /etc/yum.repos.d/sernet-samba.repo , e colar o conteúdo abaixo:

Download: [sernet-samba.repo](https://github.com/marcellosquillante/AccessControl/blob/master/sernet-samba.repo)
