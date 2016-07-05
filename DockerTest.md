#Docker测试#

>在上一节安装完成后，需要对所安装的Docker进行验证,正如官方文档所说[Verify your installation](https://docs.docker.com/engine/getstarted/step_one/)


##几个重要的概念##

###image镜像###

- 镜像就是一个只读的模板。比如，一个镜像可以包含一个完整的Ubuntu系统，并且安装了apache
- 镜像可以用来创建Docker容器


###container容器###

- Docker用容器来运行应用。容器是从镜像创建出来的实例（好有面向对象的感觉，类和对象），它可以被启动、开始、停止和删除

###仓库###

- 这个好理解了，就是放镜像的文件的场所。比如最大的公开仓库是Docker Hub，感觉这货和github差不多


##实践##

>命令需要sudo  

	#搜索仓库中是否有该软件
	$ sudo docker search 软件名

	#查看安装docker的版本
	$ sudo docker version
	
	#查看运行的容器
	#参数-a 运行过哪些容器
	$ sudo docker ps

	#查看本机Docker中存在哪些镜像
	$ sudo Docker images
	
	$ sudo docker info
