# Docker安装 #

>环境Ubuntu  

	uname -r

## Update your apt sources ##

	$ sudo apt-get update
	$ sudo apt-get install apt-transport-https ca-certificates

## 添加Docker仓库的GPG密钥 ##

	$ sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D


## 添加Docker的APT仓库 ##

	sudo sh -c "echo deb https://apt.dockerproject.org/repo ubuntu-trusty main > /etc/apt/sources.list.d/docker.list"

	#也可以编写docker.list文件,然后保存即可
	deb https://apt.dockerproject.org/repo ubuntu-trusty main

	#更新
	$ sudo apt-get update

## 安装 ##

	$ sudo apt-get install docker-engine


## 开启docker的守护进程# #

	$ sudo service docker start


## source ##

- [Ubuntu下Docker的安装官方文档](https://docs.docker.com/engine/installation/linux/ubuntulinux/)
