# 网络发现
- [官方文档](https://www.zabbix.com/documentation/3.2/manual/discovery/network_discovery)
- zabbix提供自动网络发现功能

## 概述
优点
- 加快zabbix部署
- 简化管理
- 在快速变化的环境中高效使用zabbix

网络发现基于以下信息
- ip地址段
- 外部服务的可用性(FTP, SSH, WEB, POP3, IMAP, TCP, etc)
- 从zabbix agent接收到的信息(只支持非加密模式)
- 从SNMP agent接收到的信息

不支持
- 网络拓扑发现

网络发现基本包括两个阶段
- 发现
- 动作

## 发现
- zabbix定期扫面定义在network discovery rules中的ip地址段, 每条rule定义各自的扫描间隔
- 每条rule由单个discoverer进程处理
- 每条rule针对指定的ip地址段都有一些服务检查
- 每个主机(ip)和服务检查都会产生一个发现事件
```
Service Discovered	The service is 'up' after it was 'down' or when discovered for the first time.
Service Up	        The service is 'up', consecutively.
Service Lost	        The service is 'down' after it was 'up'.
Service Down	        The service is 'down', consecutively.
Host Discovered	        At least one service of a host is 'up' after all services of that host were 'down'.
Host Up	                At least one service of a host is 'up', consecutively.
Host Lost	        All services of a host are 'down' after at least one was 'up'.
Host Down	        All services of a host are 'down', consecutively.
```

## 动作
发现事件可以作为相应动作的基础
- 发送通知
- 增加/删除主机
- 启用/禁用主
- 将主机加入组
- 将主机从组中删除
- 将主机绑定/解绑到一个模板
- 执行远程脚本

### 创建主机

### 删除主机

### 在增加主机时创建接口
当主机通过网络发现加入时, 通过以下条件创建接口
- 检测到的服务, 假设SNMP检查成功, 一个SNMP接口会被创建
- 如果主机对zabbix agent和SNMP都有回应, 两种类型的接口都会被创建
- 未完待续

## 配置网络发现规则
- 配置 > 自动发现
- 创建自动发现规则或修改现有的规则
- 编辑规则属性

#### 规则属性
![示例](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/d_rule.png)
- IP range: 
```
# 单个ip
192.168.1.33

# 地址段
192.168.1-10

# 掩码
192.168.4.0/24

# 列表
192.168.1.1-255, 192.168.2.1-100, 192.168.2.200, 192.168.4.0/24
```
- Delay(秒): 规则执行间隔(从上一次执行结束开始算)
- Chekcs: 需要检查的列表 
```
基于协议的发现使用net.tcp.service[]检测每个主机
SNMP查询SNMP OID
zabbix agent检测agent item
# ports参数
22
22-45
22-45,55,60-70
```

## 实例
- 检测192.168.1.1-192.168.1.254有zabbix agent运行的主机
- 每隔十分钟执行一次规则
- 如果主机uptime超过24小时, 加入监控
- 如果主机downtime超过25小时, 删除
- 将linux主机加入"Linux servers"组
- 将windows主机加入"Windows servers"组
- linux主机使用OS Linux模板
- windows主机使用OS Windows模板

### 1. 定义一条规则
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/discovery.png)

### 2. 定义一个动作将发现的linux主机加入各自的组/模板
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/disc_action_1.png)

### 3. 定义一个动作将发现的windows主机加入各自的组/模板
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/disc_action_2.png)
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/disc_action_2b.png)

### 4. 定义删除主机的动作
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/disc_action_3.png)
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/network_discovery/disc_action_3b.png)

## 活动的agent自动注册
- agent可以自动向server注册, 然后server开始监控它们
配置
```
vi zabbix_agentd.conf
# 指定服务器
ServerActive=10.0.0.1

# 主机元数据, 两种方式
HostMetadata=Linux    21df83bf21bf0be663090bb8d4128558ab9b95fba66a6dbf834f8b91ae5e08ae
HostMetadataItem=system.uname
```

# 低级发现
- [官方文档](https://www.zabbix.com/documentation/3.2/manual/discovery/low_level_discovery)
- 让server根据不同实例自动创建items/triggers/graphs
- zabbix自带支持六种类型的自动发现
文件系统, 网络接口, CPU, SNMP OID, ODBC SQL, windows服务
- 只要遵循特定的json协议, 用户可以自定义发现的类型
- 自动发现流程大概结构
1. 配置 > 模板 > 自动发现, 包括需要发现的实例和根据发现的值要创建的item/trigger/graph
2. 服务器根据定义的要求向agent请求数据, agent返回json形式的数据
3. 返回的数据包含一系列宏和值的键值对, 如 "{#IFNAME}" → "lo"
4. 服务器接收到数据后, 根据定义的规则接受/过滤信息

## 文件系统自动发现
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/low_level_discovery/lld_rule_fs.png)
![](https://www.zabbix.com/documentation/3.2/_media/manual/discovery/low_level_discovery/lld_rule_fs2.png)

## ..许多示例

## 创建自定义的LLD规则
- 需要返回json格式的数据
```
{
  "data":[
  { "{#FSNAME}":"/",                           "{#FSTYPE}":"rootfs"   },
  { "{#FSNAME}":"/sys",                        "{#FSTYPE}":"sysfs"    },
  ]
}
```
