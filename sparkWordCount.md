#Word Count#

配置master参数，使用n个workder进程本地化运行spark;local[k]应该根据运行机器的CPU核数确定

	./bin/pyspark -master local[4]


指定文件到search path,便于import

	./bin/pyspark -master local[4] -py-files yourfile.py

使用本地文件系统的路径

	textFile = sc.textFile("yourpath/yourfile")

spark默认从HDFS中读取数据  

登录hadoop主节点将文件上传到HDFS上，然后再从HDFS中读入数据

	hadoop fs -put /yourpath/yourfile input

	textFile=sc.textFile("hdfs://...")
