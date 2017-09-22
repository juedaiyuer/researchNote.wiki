#日志管理工具---mysqlbinlog#

	#选项
	-d 指定数据库名称
	-o 忽略掉日志中的前n行
	-r 将输出的文本格式日志输出到指定文件
	-s 显示简单格式
	--set-charset = charname 输出为文本格式时,在文件第一行加上set names charname,在某些情况下装载数据时有用
	--start-datetime=name -stop-datetime=name 指定日期间隔内的所有日志
	--start-position=# --stop-position=# 指定位置间隔内的所有日志

##source##

- MySQL数据库开发,优化与管理维护(PDF:Page345)
