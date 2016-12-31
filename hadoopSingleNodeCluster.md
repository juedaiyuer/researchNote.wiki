#hadoop单节点运行#

edit the file etc/hadoop/hadoop-env.sh to define some parameters as follows:

	# set to the root of your Java installation
	export JAVA_HOME=/yourfile

	$ bin/hadoop

This will display the usage documentation for the hadoop script.


##官网示例##

By default, Hadoop is configured to run in a non-distributed mode, as a single Java process. This is useful for debugging.

The following example copies the unpacked conf directory to use as input and then finds and displays every match of the given regular expression. Output is written to the given output directory.

	$ mkdir input
	$ cp etc/hadoop/*.xml input
	# 正则表达式，寻找dfs开头的，后面跟1个或1个以上的字母
	$ bin/hadoop jar share/hadoop/mapreduce/hadoop-mapreduce-examples-2.7.2.jar grep input output 'dfs[a-z.]+'
	$ cat output/*






##创建本地的示例数据文件##

在hadoop文件下创建一个文件夹mytest,可以是任意位置，根据自身情况而定；用来存储本地原始数据  

mytest.txt

	this is my hadoop test,and spark

##在HDFS上创建文件目录##

	bin/hadoop fs -mkdir hdfsInput

将磁盘上文件放在HDFS的文件目录下

	$ sudo bin/hadoop fs -put mytest/mytest.txt  /hdfsInput

查看文件是否正确传入到HDFS的文件目录下

	$ bin/hadoop fs -ls /hdfsInput 
	
	$ bin/hadoop fs -cat /hdfsInput/*




##source##

- [Hadoop: Setting up a Single Node Cluster](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-common/SingleCluster.html)
