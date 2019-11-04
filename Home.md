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
```
