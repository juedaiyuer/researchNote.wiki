#mysql---二进制日志#

##日志##

###MySQL服务层日志###

1. 二进制日志
2. 慢查日志
3. 通用日志

###MySQL存储引擎层日志###

**innodb**
1. 重做日志
2. 回滚日志

---

##二进制日志##

记录了所有对MySQL数据库的修改事件,包括增删改查事件和对表结构的修改事件  

binlog命令行工具  

###格式###

	binlog_format=STATEMENT 基于段
	
####基于段的日志格式####

**优点**

1. 日志记录量相对较小,节约磁盘及网络IO
2. 只对一条记录修改或者插入,row格式所产生的日志量小于段产生的日志量

**缺点**

1. 必须要记录上下文信息,保证语句在从服务器上执行结果与主服务器相同
2. 特定函数如UUID(),user()这样非确定性函数还是无法复制；可能造成MySQL复制的主备服务器数据不一致

	mysql> show variables like 'binlog_format';

	mysql> set session binlog_format=statement;

	mysql> show binary logs; 

	mysql> flush logs;

	
**开启日志服务**

	mysql> show variables like 'log_bin'; 是否启用了日志

	vi my.cnf
	
	[mysqld]
	
	log_bin=mysql-bin 名字可以随便起(mysql-bin)

	

	mysqlbinlog 

	
####基于行的日志格式####

	#5.7版本的默认格式
	#Row格式可以避免Mysql复制中出现的主从不一致问题
	
	binlog_format=ROW
	
	
**同一SQL语句修改了10000条数据的情况下**

- 基于段的日志格式只会记录这个SQL语句
- 基于行的日志会有10000条记录分别记录每一行的数据修改

**优点**

1. 使MySQL主从复制更加安全
2. 对每一行数据的修改比基于段的复制高效
	
>误操作而修改了数据库中的数据,同时又没有备份可以恢复时,我们就可以通过分析二进制日志,对日志中记录的数据修改操作做反向处理的方式来达到恢复数据的目的  

**缺点**

1. 记录日志量较大；binlog_row_image=[FULL|MINIMAL|NOBLOB]


**查看日志**

	mysqlbinlog -vv 日志名

####基于混合的日志格式####

	binlog_format=MIXED

**特点**

- 根据SQL语句由系统决定基于段和基于行的日志格式中进行选择 
- 数据量的大小由所执行的SQL语句决定


##二进制日志格式对复制的影响##

###基于SQL语句的复制(SBR)###

- 二进制日志格式:statement

**优点**

1. 生成的日志量少,节约网络传输IO
2. 并不强制要求主从数据库的表定义完全相同


**基于行的复制(PBR)**

二进制日志格式:row




