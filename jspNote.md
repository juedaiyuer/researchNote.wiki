#jsp个人笔记#

静态网页 html/css  
动态网页 jsp,asp,php  

安装tomcat服务器  
配置环境变量  

	#set tomcat
	export TOMCAT_HOME=/home/juedaiyuer/apache-tomcat-9.0.0.M4

启动  
	startup.sh

测试是否启动成功  
	http://localhost:8080/


##tomcat的目录结构##

bin 命令文件  
conf 配置文件  
lib 所需的各种JAR文件  
logs 日志文件  
temp 临时文件  
webapp 发布web应用时,默认会将Web应用的文件发布到此目录中  
work 由jsp生成的servelet存放在此目录下  

##WEB-INF目录结构##

是web应用的安全目录,客户端无法访问,只有服务端可以访问的目录  
web.xml项目部署文件  
默认欢迎页面:index.jsp  
	
	/**
		1.配置默认欢迎页面
		2.web.xml上面添加下面的代码	
	*/
	<welcome-file-list>
		<welcome-file>/yourfile.jsp</welcome-file>
	</welcome-file-list>

classes文件夹,用以放置*.class文件  
lib文件夹,用于存放需要的jar包  


##myEclipse##

**配置**

配置JRE  
preferences-java-Installed JRES 自行add,添加你想要的jdk安装目录即可  

集成Tomcat服务器  

preferences-myEclipse-servers-tomcat 设置你想要的tomcat目录即可  

 
**虚拟路径**

**修改tomcat服务器默认端口**

/conf/server.xml

    <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443" />


javaEE方向:电子银行,网上证券交易所,铁路,中国移动...  

![jsp页面组成部分](https://github.com/juedaiyuer/my_images/blob/master/jsp.png)


**jsp指令**
page指令,通常位于jsp页面的顶部,同一个页面可以有多个page指令  
include指令,外部文件嵌入当前jsp页面的指令  
taglib指令,使用标签库定义新的自定义标签,在jsp页面启动定制行为  

	<%@page
		属性1 = "属性值" 属性2 = "属性值"...		
	%>
 

属性:  
language ;   
import 通过该属性来引用脚本语言中使用到的类文件  
contentType 用来指定jsp页面所采用的编码方式,默认text/html,ISO-8859-1  


jsp注释:  
	使用html注释	,客户端可见
	<!--html注释-->
	使用jsp注释,客户端不可见
	<%--html注释--%>
	jsp脚本注释
	//单行注释
	/**/多行注释


jsp脚本:  
在jsp页面中执行的java代码  

	<% java 代码 %>

jsp声明:  
在jsp页面中定义变量或者方法  

	<%! java 代码 %>

jsp表达式:  

	<% =表达式 %> 表达式不以分号结束

生命周期:  
jsp页面生命周期:  

1. 用户发出请求index.jsp 
2. 是否是第一次请求
3. 如果是第一次请求,jsp引擎把该jsp文件转换成为一个servlet,生成字节码文件,并执行jspInit()
4. 生成字节码文件(如果不是第一次请求,直接访问该字节码文件)
5. 解析执行,jspService()


##Jsp内置对象##

jsp内置对象是web容器创建的一组对象,不使用new关键字就可以使用的内置对象  

例子  
	
	<%
	int[] value = {60,70,80};
		for(int i:value){
			out.println(i);
		}
	%>

out对象  
jspWriter类的实例,向客户端输出内容  

*常用方法*
println() 向客户端打印字符串  
flush() 将缓存区内容输出到客户端  
clear() 清除缓冲区的内容,在flush调用会抛出异常  
clearBuffer() ...不会抛出异常  
getBufferSize() 返回缓冲区大小(字节数)  
getRemaining() 缓存区剩余  
isAutoFlush() 缓存区满,自动清空或者抛出异常  
close() 关闭输出流  


**表单提交方式**

get  
以明文的方式通过URL提交数据,数据在URL中可以看到,提交的数据最多不超过2KB,安全性较低效率较高.适合提交数据量不大,安全性不高的数据.比如:搜索,查询功能  
post  
将用户提交的信息封装在HTML HEADER内.适合提交数据量大,安全性高的用户信息.比如:注册,修改,上传等功能  

	<form name="regForm.jsp" action="动作" method="get/post">
	
	</form>


**myEclipse使用技巧**

	alt+/ 自动提示

按钮 deploy Myeclipse j2ee project to server 发布项目  








