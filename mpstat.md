#处理器统计信息---mpstat#

	#不带任何参数输出所有统计信息
	mpstat

	#输出每个CPU的统计信息
	mpstat -p ALL 

	#间隔n秒输出CPU统计信息
	mpstat -P ALL 2 5

	#输出每个处理器的中断统计信息
	
