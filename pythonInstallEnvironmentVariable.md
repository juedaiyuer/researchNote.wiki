#Linux安装python,设置环境变量#

##安装##

首先源码下载

	./configure
	make
	make test
	sudo make install


##更改使用版本##

	# 显示系统当前使用版本
	python --version 

	# 建立软连接
	sudo ln -s /yourfile/Python-3.6.0b3/python /usr/bin/python3.6

	# 基于用户修改Python版本
	# 在其home目录下创建一个alias别名即可，～/.bashrc
	alias python='/usr/bin/python3.6'

	

##source##

- [Ubuntu更改默认python版本的两种方法 python-> Anaconda](http://blog.csdn.net/u011534057/article/details/51615193)






---


