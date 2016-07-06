#Docker镜像和仓库笔记#

Docker镜像是由文件系统叠加而成的,最底端是一个引导文件系统-bootfs

	$ sudo docker run -i -t --name test ubuntu /bin/bash

>本地镜像都保存在宿主机/var/lib/docker
	
	#拉取ubuntu仓库中的所有内容
	$ sudo docker pull fedora

	#查找镜像
	$ sudo docker search puppet

	#拉取search到的镜像
	$ sudo docker pull devopsil/puppet

	#用拉取到的镜像，构建一个容器
	$ sudo docker run -i -t devopsil/puppet /bin/bash

	#登录docker hub的命令
	$ sudo docker login	

	#容器安装apache
	$ sudo docker run -i -t ubuntu /bin/bash
	# apt-get -yqq update
	# apt-get install -y apache2
	
	exit 退出容器
	
	#得到最后运行容器的ID
	$ sudo docker ps -l -q
	#提交
	$ sudo docker commit 3aca9be3b7d2 镜像仓库/镜像名
	
	$ sudo docker commit -m '提交信息' --author="作者" 3aca9be3b7d2 镜像仓库/镜像名:标签

	#查看新创建镜像的详细信息
	$ sudo docker inspect test/apache-ubuntu
		

##Dockerfile##


	#新建一个文件夹，创建Dockerfile文件
	#该目录就是构建环境，上下文
	touch Dockerfile

	#Version:0.0.1
	FROM ubuntu:14.04
	MAINTAINER juedaiyuer "juedaiyuer@gmail.com"
	RUN apt-get update
	RUN apt-get install -y nginx
	RUN echo 'Hi,I am your container'
		>/usr/share/nginx/html/index.html
	EXPOSE 80


###说明###

	FROM 基础镜像（base image）
	MAINTAINER 作者
	RUN 指令，每条指令创建一个新的镜像层，执行成功，提交该镜像层，执行下一条指令
	

###构建镜像###

	#Dockerfile文件所在目录下执行
	$ sudo docker build -t="test/webtest:v1" .

	$ sudo docker build -t="test/webtest:v1" git源地址

	
	

	




