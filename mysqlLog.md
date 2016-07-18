#MySQL日志#

##错误日志##

1. 在mysql数据库中，错误日志功能是默认开启的。并且，错误日志无法被禁止
2. 默认情况下，错误日志存储在mysql数据库的数据文件中
3. 错误日志文件通常名称为:hostname.err

---

	#DIR 指定日志路径
	#filename 日志名称,没有指定该参数时默认为主机名,重启mysql服务器即可生效
	Log_error=DIR/[filename]

	
	#错误日志的删除
	#DBA可以删除很长时间之前的错误日志



##source##

- [mysql日志详细解析](http://www.cnblogs.com/wangkongming/p/3684950.html)
