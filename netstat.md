#网络状态信息---netstat#

##命令参数##

	-a (all)显示所有选项，默认不显示LISTEN相关
	-t  指明显示TCP端口
	-u  指明显示UDP端口
	-l  仅显示监听套接字(所谓套接字就是使应用程序能够读写与收发通讯协议(protocol)与资料的程序)
	-p  显示进程标识符和程序名称，每一个套接字/端口都属于一个程序
	-n  不进行DNS轮询，显示IP(可以加速操作)
	-r	显示路由信息，路由表
	-e  显示扩展信息，例如uid等
	-s  按各个协议进行统计
	-c  每隔一个固定时间，执行该netstat命令
	-x或--unix：此参数的效果和指定"-A unix"参数相同
	-i或--interfaces：显示网络界面信息表单





>LISTEN和LISTENING的状态只有用-a或者-l才能看到

##举例##

	netstat -ntlp   //查看当前所有tcp端口·

	netstat -ntulp |grep 80   //查看所有80端口使用情况·

	netstat -an | grep 3306   //查看所有3306端口使用情况·

	#列出所有端口
	netstat -a | more

	#列出所有tcp端口
	netstat -at

	#只列出所有监听UNIX端口
	netstat -lx

	#显示所有端口的统计信息
	netstat -s

	#显示TCP或UDP端口的统计信息
	netstat -st 
	netstat -su

	#输出中显示PID和进程名称
	netstat -pt

	#输出中不显示主机，端口和用户名
	netstat -an

	#每隔一秒输出网络信息
	netstat -c

	#显示系统不支持的地址族 (Address Families)
	netstat --verbose

	#显示核心路由信息
	netstat -r

	#找出程序运行的端口
	netstat -ap | grep ssh

	#找出运行在指定端口的进程
	netstat -an | grep ':80'

	#显示网络接口列表
	netstat -i

	#显示详细信息,类似于ifconfig
	netstat -ie

##IP和TCP分析##

	#查看连接某服务端口最多的的IP地址
	netstat -ntu | grep :80 | awk '{print $5}' | cut -d: -f1 | awk '{++ip[$1]} END {for(i in ip) print ip[i],"\t",i}' | sort -nr





	#TCP各种状态列表
	


##source##

- [Linux netstat命令详解](http://www.cnblogs.com/ggjucheng/archive/2012/01/08/2316661.html)
- [netstat命令](http://man.linuxde.net/netstat)
	
