#mysql复制功能#

MySQL复制功能提供分担读负载  

![mysql负担读负载](http://img.blog.csdn.net/20160622101553609)

为高可用,灾难恢复,备份提供更多的选择  

**复制解决了什么问题**

- 实现在不同服务器上的数据分布 
- 利用二进制日志增量进行 
- 不需要太多的带宽
- 但是使用基于行的复制在进行大批量更改时会对带宽带来一定的压力 
- 特别是跨IDC环境进行复制 
- 应该分批进行 
- 实现数据读取的负载均衡,需要其它组件配合完成,利用DNS轮询的方式把程序的读连接到不同的备份数据库；使用LVS,haproxy这样的代理方式
- 非共享架构,同样的数据分布在多台服务器上,增强了数据安全性
- 利用备库的备份来减少主库负载,复制并不能代替备份
- 方便进行数据库高可用的部署,避免MySQL单点失败
- 实现数据库高可用和故障切换
- 实现数据库在线升级

##MySQL复制工作方式##

![mysql复制结构图](http://img.blog.csdn.net/20160623113445493)

1. 主将变更写入二进制日志
2. 从读取主的二进制日志变更并写入到relay_log中
3. 在从上重放relay_log中的日志

###基于日志点的复制配置步骤###

**在主DB服务器上建立复制帐号**

	#建议复制帐号只对存在从服务器的网段进行授权
	CREATE USER 'repl'@'ip段' IDENTIFIED BY 'password';

	#授权
	GRANT REPLICATION SLAVE ON *.* TO 'repl'@'ip段';

**配置主数据库服务器**

	bin_log=mysql-bin

	server-id=100

**配置从数据库服务器**

	bin_log=mysql-bin
	server-id=101
	relay_log=mysql-relay-bin
	
	log_slave_update=on 可选
	read_only=on 可选

**初始化从服务器数据**

>主服务器的数据拷贝到从服务器  

	mysqldump --master-data=2 -single-transaction

>逻辑备份  
>使用这个命令会对表进行加锁,影响数据库并发性；在一个访问非常频繁进行备份会造成大量的阻塞  


	xtarbackup --slave-info

>热备份  

**启动复制链路**




