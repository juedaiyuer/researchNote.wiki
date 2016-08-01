#进程和内核线程的统计信息---pidstat#

	#输出所有活跃和非活跃的任务
	pidstat -P ALL

	#IO统计信息,系统进行繁重IO时,那些占用大量资源的进程
	#刷新间隔	
	pidstat -d 2 

	#输出某个选定进程的统计信息
	pidstat -t -p 进程id 刷新间隔时间  输出次数
	
	$ pidstat -t -p 1093 2 5

	#内存使用情况
	pidstat -rh 2 3

	#输出包含某个特定字符串的进程信息
	pidstat -G 字符串

	#输出实时的进程优先级和调度信息
	pidstat -r	




























