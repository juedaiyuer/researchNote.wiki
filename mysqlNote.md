#MYSQL笔记#

##JOIN##

根据两个或多个表中的列之间的关系,来查询数据  

**内连接**

Inner Join  
表中存在至少一个匹配  

![内连接集合关系图](https://github.com/juedaiyuer/my_images/blob/master/innerJoin.png)


**左外连接**

Left Outer Join  

![内连接集合关系图](https://github.com/juedaiyuer/my_images/blob/master/leftOuterJoin.png)


**右外连接**

集合图类似于左外连接,只不过是以右集合为主的处理方式  
从右表那里返回所有的行,即使左表没有匹配的行  
参照下面的语法,右表为table_name2  

关键语法  

	SELECT column_name(s)
	FROM table_name1
	RIGHT JOIN table_name2 
	ON table_name1.column_name=table_name2.column_name

**全连接**





---

1. w3school
2. imooc-MySQL开发技巧
