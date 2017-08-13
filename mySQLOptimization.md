# mysql数据库优化笔记 #

**避免出现页面访问错误**

- 由于数据库连接timeout产生页面5XX错误 
- 由于慢查询造成页面无法加载 
- 由于阻塞造成数据无法提交 


**增加数据库的稳定性**

- 很多数据库问题都是由于低效的查询引起的

**优化用户体验**

- 流畅页面的访问速度
- 良好的网站功能体验

![mysql优化金字塔](http://img.blog.csdn.net/20160617091540260)


**sakila数据库**

对于一个全新的Mysql服务器,没有任何数据供我们测试和使用  

mysql提供的样本数据库  

基本的操作以及压力测试  


[sakila下载位置](http://dev.mysql.com/doc/index-other.html)

	unzip sakila-db.zip 
	
	cd sakila-db	
	
	mysql -uroot -p <sakila-schema.sql
	mysql -uroot -p <sakila-data.sql

	-登陆mysql
	
	show databases;
	mysql> use sakila;

## SQL及索引优化 ##

**如何发现有问题的SQL**

**慢查日志**

	show variables like 'slow_query_log'
	set global slow_query_log_file='/home/mysql/sql_log/mysql-slow.log'
	set global log_queries_not_using_indexes=on;
	set global long_query_time=1

## 记录 ##

- 输出本地wordpress博客
	

