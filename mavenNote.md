#maven笔记#

开发项目,需要下载各种各样的jar包,有用的,没用的,冲突的,项目还没有开始开发就臃肿的可以不要不要的.  
项目管理工具,Maven,Ant,gradle...  

bin:包含了mvn的运行脚本  
boot:包含了一个类加载器的框架  

##配置环境变量##

	vim /etc/profile	//配置环境变量
	
	#maven set
	export M2_HOME=/home/juedaiyuer/apache-maven-3.3.9
	export M2=$M2_HOME/bin
	export PATH=$M2:$PATH

	保存

	source profile //不用重启

	mvn -version

	Apache Maven 3.3.9 (bb52d8502b132ec0a5a3f4c09453c07478323dc5; 2015-11-11T00:41:47+08:00)
	Maven home: /home/juedaiyuer/apache-maven-3.3.9
	Java version: 1.8.0_65, vendor: Oracle Corporation
	Java home: /usr/jdk1.8.0_65/jre
	Default locale: zh_CN, platform encoding: UTF-8
	OS name: "linux", version: "3.19.0-56-generic", arch: "i386", family: "unix"


##maven目录结构##

	src
		-main
			-java
				-package(自定义包名)
		-test
			-java
				-package(自定义包名)
		-resources(资源文件)


##第一次maven测试##

	//maven测试中用到
	mkdir -p src/main/java test/java

	/main/java/maventest 目录	
	
	package maventest

	public class HelloWorld
	{
		public String sayHello()
		{
			return "Hello World!";
		}
	}

	
	/test/java/maventest	
	
	package maventest

	import org.junit.*;
	import org.Assert.*;

	public class  HelloWorldTest() {
		@Test
		public void testHello()
		{
			Assert.assertEquals("Hello World!",new HelloWorld().sayHello());
		}
	}
	

**配置pom.xml**

在struts文件的lib,struts2-core文件(jar),META-INF/maven/org.apache.struts/struts2-core/pom.xml复制过来  





##Eclipse上使用maven##

本机环境-ubuntu  

groupId 项目的包名  
artifactId 模块名(标准格式:项目名-模块名)  

默认仓库下载地址: /home/juedaiyuer/.m2/repository  
也可以设置仓库,放置在你的项目文件中,配置文件settings.xml  



##pom.xml##

	<modelVersion> 指定了当前的pom的版本

	<groupId> 反写的公司网址+项目名
	<artifactId> 项目名+模块名
	<version> 版本号 第一个数字:大版本号 第二个数字:分支版本号 第三个数字:小版本号



坐标 groupId, artifactId, packaging, version  
maven坐标格式:groupId:artifactId:packaging:version  

snapshot 快照  
alpha 内部测试  
beta 公测  
Release 稳定  
GA 正式发布  










##maven的依赖管理##

	<dependencies>
	<dependency>
	  <groupId>junit</groupId>
	  <artifactId>junit</artifactId>
	  <version>3.8.1</version>
	  <scope>test</scope>
	</dependency>
	</dependencies>



---

#source#

1. imooc 项目管理利器--maven



