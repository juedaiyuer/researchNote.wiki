#个人环境变量设置#

修改配置文件后,必须注销重新登录才能生效,使用source不用重新登录.  


/etc/profile下的环境变量的个人使用  

	#java set
	export JAVA_HOME=/usr/jdk1.8.0_65
	export PATH=$JAVA_HOME/bin:$PATH
	export CLASSPATH=.:/usr/jdk1.8.0_65/jre/lib

	#hadoop set
	export HADOOP_HOME=/usr/hadoop-2.7.1
	export PATH=$HADOOP_HOME/bin:$PATH

	#maven set
	export M2_HOME=/home/juedaiyuer/apache-maven-3.3.9
	export M2=$M2_HOME/bin
	export PATH=$M2:$PATH

	#set tomcat
	export TOMCAT_HOME=/home/juedaiyuer/apache-tomcat-9.0.0.M4

	#mysql5.6 set
	export MYSQL_HOME=/opt/mysql/server-5.6/bin



