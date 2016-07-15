#Docker搭建MySQL#

##官方提供方案##

###搭建###

- [dockerfile的git源地址](https://github.com/docker-library/mysql/blob/f7a67d7634a68d319988ad6f99729bfeaa84ceb2/5.7/Dockerfile)


	#本地目录构架镜像
	#docker-entrypoint.sh脚本应与dockerfile在同一目录
	$ sudo docker build -t="juedaiyuer/mysql:v1" .


###运行###

	
---

##拉取最新版的MySQL##

	$sudo docker pull mysql:latest

##创建容器##

	$ docker run --name mysql -v /yourfile:/var/lib/mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=你的密码 -d mysql:latest



	



##source##

- [docker官方搭建MySQL](https://hub.docker.com/_/mysql/)
