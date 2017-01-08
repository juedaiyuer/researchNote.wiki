#sparkstream笔记&&官方文档翻译---Spark Streaming Programming Guide#

##Overview##

Spark Streaming is an extension of the core Spark API that enables scalable(扩展), high-throughput（高吞吐量）, fault-tolerant stream processing of live data streams. Data can be ingested from many sources like Kafka, Flume, Kinesis, or TCP sockets, and can be processed using complex algorithms expressed with high-level functions like map, reduce, join and window. Finally, processed data can be pushed out to filesystems, databases, and live dashboards. In fact, you can apply Spark’s machine learning and graph processing algorithms on data streams.


Internally, it works as follows. Spark Streaming receives live input data streams and divides the data into batches（一批）, which are then processed by the Spark engine to generate the final stream of results in batches.

Spark Streaming provides a high-level abstraction called discretized（离散化） stream or DStream, which represents a continuous stream of data. DStreams can be created either from input data streams from sources such as Kafka, Flume, and Kinesis, or by applying high-level operations on other DStreams. Internally, a DStream is represented as a sequence of RDDs.



##A Quick Example##

First, we import StreamingContext, which is the main entry point for all streaming functionality. We create a local StreamingContext with two execution threads, and batch interval of 1 second.

官方文档的操作代码

	from pyspark import SparkContext
	from pyspark.streaming import StreamingContext

	# Create a local StreamingContext with two working thread and batch interval of 1 second
	sc = SparkContext("local[2]", "NetworkWordCount")
	ssc = StreamingContext(sc, 1)

对于第一次使用Spark Streaming的开发者而言，SparkContext是编写Spark程序用到的第一个类

Using this context, we can create a DStream that represents streaming data from a TCP source, specified as hostname (e.g. localhost) and port (e.g. 9999).

	# Create a DStream that will connect to hostname:port, like localhost:9999
	lines = ssc.socketTextStream("localhost", 9999)


This lines DStream represents the stream of data that will be received from the data server. Each record in this DStream is a line of text. Next, we want to split the lines by space into words.
	
	# Split each line into words
	words = lines.flatMap(lambda line: line.split(" "))

flatMap is a one-to-many DStream operation that creates a new DStream by generating multiple new records from each record in the source DStream. In this case, each line will be split into multiple words and the stream of words is represented as the words DStream. Next, we want to count these words.



##source##

- [Spark Streaming Programming Guide](http://spark.apache.org/docs/latest/streaming-programming-guide.html)
- [实时流计算Spark Streaming原理介绍---博客园---石山园](http://www.cnblogs.com/shishanyuan/p/4747735.html)
