#MySQL5.7---复制笔记#

##复制基础##

MySQL的复制是异步复制  

主从同步,会有一定的延迟时间  

![mysql主从同步图](http://img.blog.csdn.net/20160616102712811)

MySQL的复制是基于BinLog日志  

**三种日志格式**

1. Statement:存储SQL语句,存储日志量是最小的
2. Row:存储event数据,存储日志量大,但是不能很直接的进行读取
3. Mixed:介于两者之间,对于不确定的操作使用Row记录,如果每天数据操作量很大,产生的日志较多,可以考虑该格式

生产环境下,推荐使用Row和Mixed;  

MySQL复制可以对整个实例进行复制,也可以对实例中的某个库或某个表进行复制  

**Master端**

	binlog-do-db
	binlog-ignore-db


**slave端**

	replicate-do-db
	replicate-ignore-db
	replicate-do-table
	replicate-ignore-table
	replicate-wild-do-table
	replicate-wild-ignore-table

**复制类型**

1. 基于二进制日志的复制
2. 使用GTID完成基于事务的复制


MySQL支持半同步复制  

**5.7之前**
![mysql半同步复制](http://img.blog.csdn.net/20160616105521839)

**5.7之后waiting slave dump上移了一位**


##基于日志点的复制##

**在Master端建立复制用户**
	
	create user 'dba'@'192.168.3.%' identified by 'yourpassword';
	grant replication slave on *.* to 'dba'@'192.168.3.%';

**备份Master端的数据,并在slave端恢复**

**使用change master命令配置复制**


##主从复制(master/slave)配置##




---

##source##

1. imooc
2. [mysql官方文档---Replication](http://dev.mysql.com/doc/refman/5.7/en/replication.html)









