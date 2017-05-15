# jdk的具体安装 #

## 源代码安装 ##

	#java set
	export JAVA_HOME=/usr/jdk1.8.0_65
	export PATH=$JAVA_HOME/bin:$PATH
	export CLASSPATH=.:/usr/jdk1.8.0_65/jre/lib

	#避免重启生效
	source profile 


## apt-get安装方法 ##

	sudo apt-get install software-properties-common
	sudo add-apt-repository ppa:webupd8team/java
	sudo apt-get update
	sudo apt-get install oracle-java8-installer
