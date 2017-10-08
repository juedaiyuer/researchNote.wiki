# jdk的具体安装 #

- [Oracle官方网站](http://www.oracle.com/technetwork/java/javase/overview/index.html)
- [个人wiki 环境变量设置](https://github.com/juedaiyuer/researchNote/wiki/environmentVariable)

![java/jdk.PNG](https://github.com/juedaiyuer/my_images/blob/master/java/jdk.PNG)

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


## 环境变量 ##

**window解释**

JAVA_HOME。就是指java安装目录。这算是一个规定了，以后不管是oracle、tomcat或者其他需要用jdk、jrm的软件，都是直接去找操作系统中这个环境变量。或许你就是最先使用到这个环境变量的，比如你设置path的时候是“;%JAVA_HOME%\bin”，来代替“C:\Program Files (x86)\Java\bin”。“%JAVA_HOME%”就是使用了JAVA_HOME环境变量。  

PATH环境变量。作用是指定java命令搜索路径。我们需要把 jdk安装目录下的bin目录增加到现有的PATH变量中，bin目录中包含经常要用到的可执行文件如javac、java、javaw等，设置好 PATH变量后，就可以在任何目录下执行javac/java等工具了。如果不进行设置，那你就只能先进入到这个目录下，才能使用那些命令了（当然也非未尝不可）。  

CLASSPATH环境变量。他告诉Java执行环境，在哪些目录下可以找到您所要执行的Java程序所需要的类或者包。通俗的说它的作用与import、package关键字有关，我们写的java源码中，当然会包含别人提供的工具类，比如当你写下improt java.util.*时，编译器面对import关键字时，就需要知道你要引入java.util这个package中的类到底在哪里。与上面的一样，如果不告诉，他就默认在当前目录下，而如何告诉它呢？就是设置CLASSPATH。  



## source ##

- [JAVA配置环境变量的意义](http://www.cnblogs.com/huangbingzhi/p/4277160.html)
