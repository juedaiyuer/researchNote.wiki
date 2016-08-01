#iostat#

	#输出CPU和输入/输出（I/O）的统计信息
	iostat

	#只输出CPU的统计信息
	iostat -c 

	#只输出磁盘的输入/输出统计信息
	iostat -d

	#只输出某个磁盘的输入/输出统计信息
	iostat -p 磁盘设备名

	#输出逻辑卷管理（LVM）的统计信息
	iostat -N
