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
	RUN echo 'Hi,I am your container' > /usr/share/nginx/html/index.html
	EXPOSE 80


###说明###

	FROM 基础镜像（base image）
	MAINTAINER 作者
	RUN 指令，每条指令创建一个新的镜像层，执行成功，提交该镜像层，执行下一条指令
	

###构建镜像###

	#Dockerfile文件所在目录下执行
	$ sudo docker build -t="test/webtest:v1" .

	$ sudo docker build -t="test/webtest:v1" git源地址

	#忽略Dockerfile的构建缓存
	$ sudo docker build --no-cache -t="test/webtest:v1" .

	#Ubuntu系统的Dockerfile模板
	#ENV设置环境变量，用来表明最后的该模板最后的更新日期
	FROM ubuntu:14.04
	MAINTAINER juedaiyuer "juedaiyuer@gmail.com"
	ENV REFRESHED_AT 2016-7-8	
	RUN apt-get -qq update

>如果想要刷新一个构建，只需要更改REFRESHED_AT的日期，运行后续指令即apt-get update语句  

	#镜像是如何构建出来
	$ sudo docker history 容器ID
	#构建镜像后启动，-d 分离方式后台运行
	$ sudo docker run -d -p 80 --name nginx_web 685863f4917a  nginx -g "daemon off;"
	
	#容器的80端口映射到了宿主机的32768端口
	$ sudo docker ps -l
	CONTAINER ID        IMAGE               COMMAND                  CREATED              STATUS              PORTS                   NAMES
	25808bc61bfa        685863f4917a        "nginx -g 'daemon off"   About a minute ago   Up About a minute   0.0.0.0:32768->80/tcp   nginx_web

	$ sudo docker port 容器名/ID 80
	0.0.0.0:32768

	$ curl localhost:32768
	Hi,I am your container

###Dockerfile指令###

[官方文档](https://docs.docker.com/engine/reference/builder/)

####CMD#### 

容器被启动后要执行的命令  

docker run命令行指定的运行命令会覆盖Dockerfile中的CMD命令  

	#dockerfile
	CMD ["/bin/bash"]

	#不需要在docker run命令后指定运行命令
	$ sudo docker run -i -t 容器ID
	
	$ sudo docker run -i -t 容器ID /bin/ps
	PID TTY          TIME CMD
	1 ?        00:00:00 ps

####ENTRYPOINT####

	


	
	

	
	

	




