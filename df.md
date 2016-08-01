#df#

	#以人类可读形式显示输出
	df -h 

	#生成总计
	df -h --total

	#显示文件系统的 inode 数目
	df -i 

	#生成总计
	df -i --total

	#显示特定文件系统已使用的空间
	df -h 文件系统名称
	$ df -h /dev/sda1

	#输出所有已挂载文件系统的类型
	df -T

	#按块大小输出文件系统磁盘使用情况
	df -K

	#输出文件系统的inode信息
	df -i

	#网络文件系统也挂载在Linux上,只打印本地文件系统磁盘的使用情况
	df -l

	#打印特定文件系统类型的磁盘使用情况
	df -t ext4

	#排除特定的文件系统类型
	df -x ext3

	#只打印特定的字段
	df --output=field_name1,field_name2,field_name3...

##source##

- [RHCE系列（三）：如何使用Linux工具集生成和发送系统活动报告](https://linux.cn/article-6512-1-rel.html)
- [Linux中df命令的11个例子](https://linux.cn/article-6466-1.html)
