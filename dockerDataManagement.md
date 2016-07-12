#Docker数据管理#

##Data volumes 数据卷##

数据卷是一个由 UFS 文件系统专门设计的的特殊目录,它可以提供很多有用的特性：  
- 数据卷可以在容器之间共享和重用
- 对数据卷的改变是立马生效
- 当你更新数据卷中的数据的时候,不会被包含到 image 中
- 卷会一直存在直到没有容器使用他们

###添加一个数据卷###

	# 创建一个新的卷到容器的 /webapp
	$ sudo docker run -d -P --name web -v /webapp training/webapp python app.py

	#dockerfile中使用volume来添加一个或者多个新的卷到该image创建的任意容器


###挂载一个主机目录作为数据卷###

	#dockerfile 中不能用,各种操作系统的文件路径格式不一样,所以不一定适合所有的主机
	$ sudo docker run -d -P --name web -v /src/webapp:/opt/webapp training/webapp python app.py

