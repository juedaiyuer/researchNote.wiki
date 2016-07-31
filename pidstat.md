#进程和内核线程的统计信息---pidstat#

	#输出所有活跃和非活跃的任务
	pidstat -P ALL

	#IO统计信息,系统进行繁重IO时,那些占用大量资源的进程
	#刷新间隔	
	pidstat -d 2 

