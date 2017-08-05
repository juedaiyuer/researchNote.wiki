# mysql共享表空间和独立表空间 #

Innodb 将存储的数据按照表空间(tablespace)进行存放，默认配置下，会有一个初始大小10M，名为：ibdata1的文件，这就是默认的表空间文件。

配置文件中的设置  

默认设置

	mysql> show variables like 'innodb_data_file_path';
	+-----------------------+------------------------+
	| Variable_name         | Value                  |
	+-----------------------+------------------------+
	| innodb_data_file_path | ibdata1:10M:autoextend |
	+-----------------------+------------------------+
	1 row in set (0.00 sec)

生成文件默认是在data目录下。

## source ##

- [MySQL共享表空间和独立表空间](http://www.cnblogs.com/cuisi/p/6519939.html#undefined)
