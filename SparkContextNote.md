#SparkContext笔记#

用过Spark的开发者都知道SparkContext是编写Spark程序用到的第一个类，足以说明SparkContext的重要性  
如把Spark集群当作服务端,Spark Driver就是客户端，SparkContext则是客户端的核心;SparkContext用于连接Spark集群，创建RDD，累加器（accumlator）,广播变量（broadcast variables）  

![sparkcontext.png](https://github.com/juedaiyuer/my_images/blob/master/spark/sparkcontext.png)


##source##

- [Spark——SparkContext简单分析](http://www.cnblogs.com/softlin/p/5792126.html)