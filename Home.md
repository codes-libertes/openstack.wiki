Welcome to the openstack wiki!

# 1.Install all services
### # keystone
```
root@kali:~# systemctl start mysql
root@kali:~# systemctl status mysql
root@kali:~# mysql
MariaDB [(none)]> CREATE DATABASE keystone;
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'localhost' \
     -> IDENTIFIED BY 'KEYSTONE_DBPASS';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%' \
     -> IDENTIFIED BY 'KEYSTONE_DBPASS';
MariaDB [(none)]> show databases;
MariaDB [(none)]> FLUSH PRIVILEGES;
MariaDB [(none)]> quit;
root@kali:~# apt-get install keystone
root@kali:~# vim /etc/keystone/keystone.conf
root@kali:~# su -s /bin/sh -c "keystone-manage db_sync" keystone
root@kali:~# keystone-manage fernet_setup --keystone-user keystone --keystone-group keystone
root@kali:~# keystone-manage credential_setup --keystone-user keystone --keystone-group keystone
root@kali:~# vim /etc/apache2/apache2.conf
root@kali:~# service apache2 restart
root@kali:~# service apache2 status
root@kali:~# export OS_USERNAME=admin
root@kali:~# export OS_PASSWORD=xxx
root@kali:~# export OS_PROJECT_NAME=admin
root@kali:~# export OS_USER_DOMAIN_NAME=Default
root@kali:~# export OS_PROJECT_DOMAIN_NAME=Default
root@kali:~# export OS_AUTH_URL=http://controller:5000/v3
root@kali:~# export OS_IDENTITY_API_VERSION=3
root@kali:~# openstack domain create --description "An Example Domain" example
```
