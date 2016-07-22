#文本分析工具---awk#

简单来说awk就是把文件逐行的读入，以空格为默认分隔符将每行切片，切开的部分再进行各种分析处理  

完整的awk脚本通常用来格式化文本文件中的信息  

	#使用方法
	awk '{pattern+action}' {filename}


##调用awk##

	#命令行方式
	#F参数选择分隔符
	awk [-F field-separator] 'commands' file

	#shell脚本方式
	#!/bin/awk

	#将所有的awk命令写在一个单独文件,然后调用
	awk -f awk.script file


##入门实例##

	$ last -n 5
	juedaiyu pts/24       :0               Fri Jul 22 10:35 - 11:42  (01:06)
	juedaiyu pts/12       :0               Fri Jul 22 09:45 - 11:42  (01:56)
	juedaiyu pts/9        :0               Fri Jul 22 09:39   still logged in
	juedaiyu pts/1        :0               Fri Jul 22 09:32 - 09:32  (00:00)
	juedaiyu :0           :0               Fri Jul 22 09:11   still logged in 

	#如果只是显示最近登录的5个帐号
	#awk工作流程:
	#1.读入由\n换行符分割的一条记录,然后将记录按指定的域分隔符划分域
	#2.$0表示所有域,$1表示第一个域...
	#默认分隔符是'空白键'或'tab键'
	last -n 5 | awk '{print $1}'

	#只是显示/etc/passwd的账户
	#用到了指定分隔符
	$ cat /etc/passwd | awk -F ':' '{print $1}'






##source##

- [linux awk命令详解](http://www.cnblogs.com/ggjucheng/archive/2013/01/13/2858470.html)
