#php安装#

##源码安装(php7)##

	tar -xzvf php-7.0.9.tar.gz
	
	#安装相关依赖
	sudo apt-get install libxml2-dev
	
	#进入目录
	cd php-7.0.9
	
	#编译
	./configure

	#安装
	sudo make clean && make && make install

	#选做步骤
	#测试
	make test

	#查看编译成功后PHP7安装目录
	#lib扩展库目录
	#确保至少存在mysqli.so,pdo_mysql.so,这两个动态库,MySQL通信所用
	/usr/local/php7/lib/php/extensions/


##ubuntu默认安装##

	#默认安装php5
	sudo apt-get install php5
	

##检测##

	#创建phpinfo服务器探针
	<?php
		phpinfo();
	?>
