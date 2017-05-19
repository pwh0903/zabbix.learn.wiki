# 安装zabbix-server centos7

## 0. 安装需求
```
yum install httpd
yum install mysql 
```

## 1. 安装zabbix-server
```
rpm -ivh http://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm
yum install zabbix-server-mysql zabbix-web-mysql

setenforce 0

systemctl stop firewalld
systemctl disable firewalld
```

## 2. 配置数据库
```
mysql -uroot -p<root_password>
create database zabbix character set utf8 collate utf8_bin;
grant all privileges on zabbix.* to zabbix@localhost identified by '<password>';
quit;
```

## 3. 导入初始schema和数据
```
zcat /usr/share/doc/zabbix-server-mysql-3.2.*/create.sql.gz | mysql -uzabbix -p zabbix
```

## 4. 修改zabbix_server.conf中关于数据库配置的部分
```
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=<password>
```

## 5. 启动zabbix-server
```
systemctl start zabbix-server
systemctl enable zabbix-server
```

## 6. 配置selinux(可选)
```
setsebool -P httpd_can_connect_zabbix on
systemctl start httpd
```

# 安装zabbix-agent
## 1. centos7 / red hat7
```
rpm -ivh http://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm
yum install -y zabbix-agent
systemctl start zabbix-agent
systemctl enable zabbix-agent
```

## 2. centos6 / red hat 6
```
http://repo.zabbix.com/zabbix/3.2/rhel/6/x86_64/zabbix-agent-3.2.4-1.el6.x86_64.rpm
yum install -y zabbix-agent
service zabbix-agent start
chkconfig zabbix-agent on
```

## 3. debian / ubuntu
```
# ubuntu 14.04 LTS
wget http://repo.zabbix.com/zabbix/3.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_3.2-1+trusty_all.deb
dpkg -i zabbix-release_3.2-1+trusty_all.deb
apt-get update

# ubuntu 16.04 LTS
wget http://repo.zabbix.com/zabbix/3.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_3.2-1+xenial_all.deb
dpkg -i zabbix-release_3.2-1+xenial_all.deb
apt-get update

apt-get install zabbix-agent
service zabbix-agent start
```

# 安装zabbix-proxy(可选)
- zabbix-proxy-mysql
- zabbix-proxy-pgsql
- zabbix-proxy-sqlite3
## 1. 安装zabbix-proxy
```
rpm -ivh http://repo.zabbix.com/zabbix/3.2/rhel/7/x86_64/zabbix-release-3.2-1.el7.noarch.rpm

# ubuntu 14.04 LTS
wget http://repo.zabbix.com/zabbix/3.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_3.2-1+trusty_all.deb
dpkg -i zabbix-release_3.2-1+trusty_all.deb
apt-get update

# ubuntu 16.04 LTS
wget http://repo.zabbix.com/zabbix/3.2/ubuntu/pool/main/z/zabbix-release/zabbix-release_3.2-1+xenial_all.deb
dpkg -i zabbix-release_3.2-1+xenial_all.deb
apt-get update

# centos/redhat
yum install zabbix-proxy-mysql
```
## 2. 创建数据库操作
- 1. 创建数据库和用户
- 2. 导入初始schema
```
# 检查具体版本
rpm -q zabbix-proxy-mysql
zcat /usr/share/doc/zabbix-proxy-mysql-3.2.X/create.sql.gz | mysql -u<username> zabbix
```

## 3. 启动zabbix proxy进程
```
systemctl start zabbix-proxy
```

## 4. 一般配置
- 如果zabbix server和zabbix proxy安装在同一个服务器上, 必须使用不同的数据库名, 默认都是zabbix
```
# vi /etc/zabbix/zabbix_proxy.conf
DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=zabbix
```
