#jdbc笔记#

##JDBC使用详解##

**加载驱动程序**

	Class.forName(driverClass) 加载驱动程序
	Class.forName("com.mysql.jdbc.Driver"); 加载Mysql驱动
	Class.forName("oracle.jdbc.driver.OracleDriver"); 加载Oracle驱动


*导入jdbc驱动程序包*

Tomcat导包  

![导包方式](http://img.blog.csdn.net/20160420111805681)



**获得数据库连接**

	DriverManager.getConnection("jdbc:mysql:url","username","password");

**创建Statement对象**

	conn.createStatement();


