#MySQL常用工具#

##mysql客户端连接工具##

	-u 用户名
	-p 密码
	-h 服务器IP或者域名
	-P 指定端口

	#查看当前的连接用户
	mysql> select current_user();

	#客户端字符集
	mysql> show variables like 'chara%';

	mysql -uroot -p --default-character-set = 字符集名称

	| character_set_client     | utf8
	| character_set_connection | utf8
	| character_set_results    | utf8 


	#执行选项
	#在MySQL客户端执行SQL语句,不用连接数据库执行
	--execute=statement, -e statement

	#格式化选项
	-E --vertical 按照字段顺序竖着显示
	-s --silent 去掉mysql中的线条框显示


	#错误处理选项

	-f 强制执行SQL
	-v 显示更多信息
	--show-warnings 显示警告信息

##myisampack(MyISAM表压缩工具)##

压缩后的表称为一个只读表  

	#.MYD
	myisampack [options] filename


##mysqladmin(MySQL管理工具)##

##mysqlbinlog(日志管理工具)##

	#选项
	-d 指定数据库名称
	-o 忽略掉日志中的前n行
	-r 将输出的文本格式日志输出到指定文件
	-s 显示简单格式
	--set-charset = charname 输出为文本格式时,在文件第一行加上set names charname,在某些情况下装载数据时有用
	--start-datetime=name -stop-datetime=name 指定日期间隔内的所有日志
	--start-position=# --stop-position=# 指定位置间隔内的所有日志

	


##source##

- MySQL数据库开发,优化与管理维护(PDF:Page333)
