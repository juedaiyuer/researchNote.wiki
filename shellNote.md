# shell笔记 #

	命令1&&命令2		先执行命令1,成功后执行命令2
	命令1||命令2		先执行命令1,不成功再执行命令2,命令1执行成功，不再执行命令2


## shell乱码 ##

Linux系统本身的编码设置

	cat /etc/sysconfig/i18n 

ubntu修改系统默认编码的办法  


ubuntu下修改系统默认语言为简体中文  

	apt-get install language-selector-gnome
	dpkg-reconfigure locales
	cd /var/lib/locales/supported.d/
	vim en

添加了下面的代码

	zh_CN.GBK GBK
	zh_CN.GB2312 GB2312
	zh_CN. UTF-8 UTF-8

