#PHP开发APP接口#

服务端--->数据库|缓存--->调用接口--->客户端

	#访问URL
	...api.php?format=xml

##APP通信接口定义##

- 接口地址
- 接口文件（api.php处理一些业务逻辑）
- 接口数据

##通信格式##

- XML数据
- JSON数据

##封装通信数据方法##

###PHP生成方法###

	#只能接受UTF-8编码的数据，如果传递其它格式的数据该函数会返回NULL
	json_encode($value)




##源代码##

- [源代码](https://github.com/juedaiyuer/codeworkplace/tree/master/My_PHP/APP_PHP)


