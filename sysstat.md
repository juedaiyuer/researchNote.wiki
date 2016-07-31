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


##sysstat计划任务##




---

##source##

- [Linux系统状态查看工具Sysstat](http://www.eygle.com/digest/2007/07/linux_sysstat.html)
- [高性能产品的必由之路—性能测试工具imooc](http://www.imooc.com/view/278)
