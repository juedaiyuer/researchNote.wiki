#myBatis笔记#

##添加相应的jar包##

##创建数据库和表##

	create database if not exists mybatis; 创建mybatis数据库
	use mybatis;
	CREATE TABLE user(id INT PRIMARY KEY AUTO_INCREMENT,name VARCHAR(20),age INT);
	INSERT INTO user(name,age) VALUES("闻人牧月",21);
	INSERT INTO user(name,age) VALUES("林浣溪",23);

##使用Mybatis查询表中的数据##

###添加Mybatis的配置文件###

	conf.xml




---

#source#

1. [孤傲苍狼Mybatis笔记](http://www.cnblogs.com/xdp-gacl/p/4261895.html)

