#MySQL查询优化#

##如何获取有性能问题的SQL##

1. 通过用户反馈获取存在性能问题的SQL
2. 通过慢查日志获取存在性能问题的SQL
3. 实时获取存在性能问题的SQL

开销:磁盘IO和存储日志所需要的磁盘空间  

	slow_query_log=on 启动停止记录慢查日志

	set global 启动

	通过脚本来定时的开关

	#默认情况下保存在MySQL的数据目录中
	#存储在不同的磁盘分区上
	slow_query_log_file 指定慢查日志的存储路径及文件

	#默认值为10s
	#记录所有符合条件的SQL:查询,修改,已经回滚的SQL
	#对于繁忙的系统来说,通常改为0.001秒可能比较合适
	long_query_time 指定记录慢查日志SQL执行时间的阀值
	
	log_queries_not_using_indexes 是否记录未使用索引的SQL

	
##配置##

	mysql> set global slow_query_log=on;


##常用的慢查日志分析工具##

**mysqldumpslow**

汇总除查询条件外其它完全相同的SQL,并将分析结果按照参数中所指定的顺序输出  

	mysqldumpslow -s r -t 10 slow-mysql.log

	#排序方式输出结果
	c:总次数
	t:总时间
	l:锁的时间
	r:总数据行
	ax:(x为上面的选项)平均数

	-t top
	指定取前几条作为结束输出

	
	
	
	
	



