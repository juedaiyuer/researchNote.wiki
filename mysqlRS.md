#mysql启动/停止/重启#

##启动##

	#使用service启动
	service mysql start

	#使用mysqld脚本启动
	/etc/init.d/mysql start

	#使用safe_mysqld启动
	safe_mysqld&

##停止##

	#使用service停止
	service mysql stop

	#使用mysqld脚本停止
	/etc/init.d/mysql stop

	mysqladmin shutdown 



##重启##  

	#使用service重启
	service mysqld restart

	#使用mysqld脚本启动
	/etc/init.d/mysqld restart


##source##

1. [Linux启动/停止/重启Mysql数据库的方法](http://www.cnblogs.com/linjiqin/p/3544472.html)
