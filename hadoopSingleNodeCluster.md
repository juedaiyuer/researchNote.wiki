#hadoop单节点运行#

edit the file etc/hadoop/hadoop-env.sh to define some parameters as follows:

	# set to the root of your Java installation
	export JAVA_HOME=/yourfile

	$ bin/hadoop

This will display the usage documentation for the hadoop script.


##创建本地的示例数据文件##

在hadoop文件下创建一个文件夹mytest,可以是任意位置，根据自身情况而定  

mytest.txt

	this is my hadoop test,and spark

##在HDFS上创建文件目录##

	bin/hadoop fs -mkdir hdfsInput

将磁盘上文件放在HDFS的文件目录下

	$ sudo bin/hadoop fs -put mytest/mytest.txt  /hdfsInput

查看文件是否正确传入到HDFS的文件目录下

	$ bin/hadoop fs -ls /hdfsInput 




##source##

- [Hadoop: Setting up a Single Node Cluster](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)
