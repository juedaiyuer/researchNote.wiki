#Docker构建并测试Web应用程序#

##Dockerfile##

	FROM ubuntu:14.04
	MAINTAINER juedaiyuer "juedaiyuer@gmail.com"
	ENV REFRESHED_AT 2016-07-10

	RUN apt-get update
	RUN apt-get install -y ruby ruby-dev build-essential redis-tools
	RUN gem install --no-rdoc --no-ri sinatra json redis

	RUN mkdir -p /opt/webapp

	EXPOSE 4567

	CMD [ "/opt/webapp/bin/webapp" ]


	#构建新的sinatra镜像
	$ sudo docker build -t juedaiyuer/sinatra .


	gem install json 
	ERROR:  Error installing json:
	json requires Ruby version ~> 2.0.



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
	
	#查看端口
	$ sudo docker port redis 6379

	#本地安装Redis客户端测试，客户端程序一般在redis-tools
	$ sudo apt-get -y install redis-tools
	#测试连接到Redis服务器
	$ sudo redis-cli -h 127.0.0.1 -p 32768
	127.0.0.1:32768> 
	
	
##两容器的连接##

更新Sinatra应用程序，让其连接到Redis并存储传入的参数，需要与Redis服务器对话  

###Docker网络栈-内部网络###

安装docker时，会创建一个新的网络接口，叫docker0;每个容器都会在这个接口上分配一个IP地址  

	$ ip a show docker0
	4: docker0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
		link/ether 02:42:66:f4:4d:54 brd ff:ff:ff:ff:ff:ff
		inet 172.17.0.1/16 scope global docker0
		   valid_lft forever preferred_lft forever
		inet6 fe80::42:66ff:fef4:4d54/64 scope link 
		   valid_lft forever preferred_lft forever

- docker0接口符合RFC1918的私有IP地址，范围是172.16～172.30 
- 接口本身的地址127.17.42.1,即这个Docker网络的网关地址 
- 默认172.17.x.x作为子网地址，如果被占用，会尝试其它范围 
- 虚拟的以太网桥，用于连接容器和本地宿主网络

	#容器里内的eth0接口
	$ sudo docker run -t -i ubuntu /bin/bash
	root@d74391e80f73:/# ip a show eth0
	11: eth0@if12: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default 
		link/ether 02:42:ac:11:00:02 brd ff:ff:ff:ff:ff:ff
		inet 172.17.0.2/16 scope global eth0
		   valid_lft forever preferred_lft forever
		inet6 fe80::42:acff:fe11:2/64 scope link 
		   valid_lft forever preferred_lft foreve

	inet 172.17.0.2

	#容器内跟踪对外通信的路由
	root@d74391e80f73:/# apt-get -yqq update && apt-get install -yqq traceroute
	root@d74391e80f73:/# traceroute google.com
	traceroute to google.com (37.61.54.158), 30 hops max, 60 byte packets
	 1  172.17.0.1 (172.17.0.1)  0.074 ms  0.038 ms  0.040 ms

###配置建立连接###

	#Docker的iptables和NAT配置

---

##source##

[Docker从入门到实践笔记（一）](http://my.oschina.net/renguijiayi/blog/353835)
	

	
