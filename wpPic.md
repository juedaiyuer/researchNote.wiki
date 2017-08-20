# wordpress图片库 #


## 文件上传的大小限制 ##

外观-编辑-模板函数functions.php


wp是用php语言开发，建议通过修改php目录下的php.ini文件来破除文件大小的限制。

	#upload_max_filesize = 2M 
	upload_max_filesize = 64M

	#post_max_size = 8M
	post_max_size = 64M

	#max_execution_time = 30
	max_execution_time = 300

修改完后，需要重新启动apache服务器

	service apache2 restart

记：在使用多站点之后，配置无效了。  

## functions.php设置 ##

	# upload size my set 
	@ini_set( 'upload_max_size' , '64M' );
	@ini_set( 'post_max_size', '64M');
	@ini_set( 'max_execution_time', '300' );

记：配置无效

## .htacess修改配置 ##

	# upload size my set 
	php_value upload_max_filesize 64M
	php_value post_max_size 64M
	php_value max_execution_time 300
	php_value max_input_time 300

记：配置无效


## source ##

- [wordpress上增加文件上传的大小限制(多种实现方法)](http://www.landui.com/help/show-5149.html)
- [修改WordPress上传文件大小限制的三种方法](http://www.511yj.com/wordpress-file-size.html)
