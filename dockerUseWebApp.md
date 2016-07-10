#Docker构建并测试Web应用程序#

##Dockerfile##

	FROM ubuntu:14.04
	MAINTAINER juedaiyuer "juedaiyuer@gmail.com"
	ENV REFRESHED_AT 2016-07-10

	RUN apt-get update
	RUN apt-get -y install ruby ruby-dev build-essential redis-tools
	RUN gem install --no-rdoc --no-ri sinatra json redis

	RUN mkdir -p /opt/webapp

	EXPOSE 4567

	CMD [ "/opt/webapp/bin/webapp" ]


	#构建新的sinatra镜像
	$ sudo docker build -t juedaiyuer/sinatra .

##创建Sinatra容器##

	#sinatra web应用程序的源代码
	
	
