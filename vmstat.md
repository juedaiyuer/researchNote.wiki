#vmstat#

>内存，进程和分页等的简要信息  

	#列出活动和非活动的内存
	vmstat -a 

	#每X秒执行vmstat，共执行N次
	vmstat 2 6

	#带时间戳的vmstat命令
	vmstat -t 2 6 

	#统计各种计数器
	vmstat -s

	#磁盘统计信息	
	vmstat -d

	#以MB为单位输出统计信息
	vmstat -S M 1 5

