#Docker构建并测试Web应用程序#

##Dockerfile##

	FROM ubuntu:14.04
	MAINTAINER juedaiyuer "juedaiyuer@gmail.com"
	ENV REFRESHED_AT 2016-07-10

	RUN apt-get update
	RUN apt-get -y install ruby2.0 ruby2.0-dev build-essential redis-tools
	RUN gem install --no-rdoc --no-ri sinatra json redis

	RUN mkdir -p /opt/webapp

	EXPOSE 4567

	CMD [ "/opt/webapp/bin/webapp" ]


	#构建新的sinatra镜像
	$ sudo docker build -t juedaiyuer/sinatra .

##创建Sinatra容器##

	#sinatra web应用程序的源代码---sinatra/webapp/bin lib
	
	#确保webapp/bin/webapp可以执行

	#启动第一个sinatra容器
	#没有在命令行中指定命令，而是在dockerfile中的CMD指定
	$ sudo docker run -d -p 4567 --name webapp -v $PWD/webapp:/opt/webapp juedaiyuer/sinatra

	#查看执行的命令都输出了什么
	$ sudo docker logs webapp

	#类似于tail -f
	$ sudo docker logs -f webapp

	#列出sinatra进程
	$ sudo docker top webapp

	#检查sinatra的端口映射
	$ sudo docker port webapp 4567

	
##构建Redis镜像和容器##

	FROM ubuntu:14.04
	MAINTAINER juedaiyuer "juedaiyuer@gmail.com"
	ENV REFRESHED_AT 2016-07-10
	RUN apt-get update
	RUN apt-get -y install redis-server redis-tools
	EXPOSE 6379
	ENTRYPOINT ["/usr/bin/redis-server"]
	CMD []

	$ sudo docker build -t juedaiyuer/reids .

	$ sudo docker run -d -p 6379 --name redis juedaiyuer/redis 

	
	
	
