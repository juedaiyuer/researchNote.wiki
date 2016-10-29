#Docker---Oracle#

	$ sudo docker search oracle

	$ sudo docker pull wnameless/oracle-xe-11g

	#运行容器
	$ sudo docker run -d -p 2022:22 -p 1521:1521 -p 8080:8080 --name oracle 镜像名

	$ sudo docker run -d -p 2022:22 -p 1521:1521 -p 8080:8080 --name myOracle wnameless/oracle-xe-11g


##source##

- [Docker使用Oracle XE 11g](http://www.tufeiping.com/topic/156/docker%E4%BD%BF%E7%94%A8oracle-xe-11g)
