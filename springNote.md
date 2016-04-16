#Spring#

##IOC##

控制反转,应用程序本身不负责依赖对象的创建和维护,而是由外部容器负责创建和维护  
DI(依赖注入)是一种实现方式  

步骤  
1. 找IOC容器
2. 容器返回对象
3. 使用对象

实现IoC通常有三种方式:
1. 利用接口或者继承,一般以接口较多.这种实现方式和lazy load相同
2. 构造函数注入
3. 属性注入


##spring容器##

![spring Ioc container](https://github.com/juedaiyuer/my_images/blob/master/spring.png)

**配置元数据(metadata)**

*XML配置*

    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns:context="http://www.springframework.org/schema/context"
            xmlns:tx="http://www.springframework.org/schema/tx"
            xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
                    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd
                    http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-2.5.xsd">

        <bean id="..." class = "...">
			<!-- collaborators and configuration for this bean go here -->	
		</bean>
	
		<bean id="..." class="...">
		    <!-- collaborators and configuration for this bean go here -->
		</bean>
			<!-- more bean definitions go here -->	
    </beans>

**Bean的配置项**

bean id="类名" class="位置(包名.类名)"  
id:标识该bean的名称,通过factory.getBean("id")来获得实例  
class:该bean的类路径  
Singleton:默认为true,单实例模式.如果是false,即原型模式,每一次获取都是一个新的实例  
Init-method:在bean实例化后要调用的方法(已定义好)  
Destroy-method:bean从容器里删除之前要调用的方法  


**实例化容器**

spring容器:  

所在位置org.springframework.context.ApplicationContext  

实例化容器:  

	ApplicationContext context = new ClassPathXmlApplicationContext(new string[]{"services.xml","daos.xml"})

	context.getBean("id"); //方法来获取bean的实例

---

##依赖管理##


---

**单元测试**

下载junit-*.jar并引入工程 


##Eclipse中spring的配置##

project-properties:  

Java Build Path选项中加入相依赖的jar文件

---

[Building Java Projects with Maven](http://spring.io/guides/gs/maven/)

上面的文档的pom.xml定义

	<?xml version="1.0" encoding="UTF-8"?>
	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	    xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
	    <modelVersion>4.0.0</modelVersion>
	    <groupId>org.springframework</groupId>
	    <artifactId>gs-maven</artifactId>
	    <packaging>jar</packaging>
	    <version>0.1.0</version>

	    <build>
		<plugins>
		    <plugin>
		        <groupId>org.apache.maven.plugins</groupId>
		        <artifactId>maven-shade-plugin</artifactId>
		        <version>2.1</version>
		        <executions>
		            <execution>
		                <phase>package</phase>
		                <goals>
		                    <goal>shade</goal>
		                </goals>
		                <configuration>
		                    <transformers>
		                        <transformer
		                            implementation="org.apache.maven.plugins.shade.resource.ManifestResourceTransformer">
		                            <mainClass>hello.HelloWorld</mainClass>
		                        </transformer>
		                    </transformers>
		                </configuration>
		            </execution>
		        </executions>
		    </plugin>
		</plugins>
	    </build>
	</project>

mvn compile 生成target  
mvn package 在target目录下生成jar;jar的名称为artifactId-version;  
mvn install 将打包好的jar包安装到你的本地库中(.m2)  

**Declare dependencies**


	package hello;

	import org.joda.time.LocalTime;

	public class HelloWorld {
		public static void main(String[] args) {
			LocalTime currentTime = new LocalTime();
			System.out.println("The current local time is: " + currentTime);
			Greeter greeter = new Greeter();
			System.out.println(greeter.sayHello());
		}
	}


mvn compile出现error,错误原因如下:

>If you were to run mvn compile to build the project now, the build would fail because you’ve not declared Joda Time as a compile dependency in the build. 

在project标签内声明依赖关系  

	<properties>
		<java.version>1.8</java.version>
	</properties>

	<dependencies>
		<dependency>
		    <groupId>joda-time</groupId>
		    <artifactId>joda-time</artifactId>
		    <version>2.2</version>
		</dependency>
	</dependencies>


---

##spring quick start##

[官网描述方法的一个尝试](http://projects.spring.io/spring-framework/#quick-start)

	<dependencies>
		<dependency>
		    <groupId>org.springframework</groupId>
		    <artifactId>spring-context</artifactId>
		    <version>4.2.5.RELEASE</version>
		</dependency>
	</dependencies>





---

source:

1. imooc
2. spring2.0技术手册
3. [springFramework4.x参考文档ZH](https://github.com/waylau/spring-framework-4-reference)

