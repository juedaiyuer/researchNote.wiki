#性能统计工具---sysstat#

##安装##

	#Debian或deb软件包为基础的系统
	apt-get install sysstat

	#在etc目录下
	ls cron*

	$ cat cron.d/sysstat 
	# The first element of the path is a directory where the debian-sa1
	# script is located
	PATH=/usr/lib/sysstat:/usr/sbin:/usr/sbin:/usr/bin:/sbin:/bin

	# Activity reports every 10 minutes everyday
	5-55/10 * * * * root command -v debian-sa1 > /dev/null && debian-sa1 1 1

	# Additional run at 23:59 to rotate the statistics file
	59 23 * * * root command -v debian-sa1 > /dev/null && debian-sa1 60 2


##功能列表##

- iostat：统计并报告你的设备的CPU状态和I/O状态数据。
- mpstat：监控和显示关于CPU的细节信息。
- pidstat：统计正在运行的进程/任务的CPU、内存等信息。
- sar：保存和报告不同资源（CPU、内存、输入输出、网络、内核等）的详细信息。
- sadc：系统活动数据收集器，用于为sar收集后台的数据。
- sa1：读取和存储sadc的数据文件的二进制数据。
- sa2：和sar协作，用于总结每日报告。
- Sadf：以不同的格式（CSV或XML）显示sar生成的数据。
- Sysstat：解释sysstat的各种作用。
- nfsiostat-sysstat:统计NFS协议的网络文件系统的 I/O状态数据。
- cifsiostat：统计CIFS协议的网络文件系统的 I/O状态数据。




##sysstat计划任务##


##更新sysstat##

	/usr/local	默认sysstat软件包位置




---

##source##

- [Linux系统状态查看工具Sysstat](http://www.eygle.com/digest/2007/07/linux_sysstat.html)
- [高性能产品的必由之路—性能测试工具imooc](http://www.imooc.com/view/278)
