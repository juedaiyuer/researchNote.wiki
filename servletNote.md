#servlet笔记#

Servlet是在服务器上运行的小程序,一个servlet就是一个java类,并且可以通过请求-响应编程模型来访问这个驻留在服务器内存里的servlet程序  

Tomcat的容器分为四个等级,Servlet的容器管理context容器,一个context对应一个web工程  

![tomcat容器等级](http://img.blog.csdn.net/20160420181821646)




**继承关系**

1. Servlet(interface) 三个方法 Init() service() destroy()
2. GenericServlet(Abstract class) 与协议无关的Servlet
3. HttpServlet(Abstract class) 实现了http协议的servlet
4. 自定义的servlet 一般重写(覆盖)doGet()与doPost()方法

**手工编写一个Servlet**

1. 继承HttpServlet
2. 重写doGet()和doPost()
3. 在web.xml中注册Servlet


javaEE 5.0 

Superclass javax.servlet.http.HttpServlet  

快捷方式-source(shift+alt+s)-override/implements methods(重写从父类继承而来的方法)  

**index.jsp**

    <a href="servlet/HelloServlet">Get方式请求HelloServlet</a>
    <form action="servlet/HelloServlet" method="post">
		<input type="submit" value="Post方式请求HelloServlet" />
    </form>


**servlet**

	package servlet;

	import java.io.IOException;
	import java.io.PrintWriter;

	import javax.servlet.ServletException;
	import javax.servlet.http.HttpServlet;
	import javax.servlet.http.HttpServletRequest;
	import javax.servlet.http.HttpServletResponse;
	import javax.xml.ws.Response;

	public class HelloServlet extends HttpServlet {

		@Override
		protected void doGet(HttpServletRequest request, HttpServletResponse response)
				throws ServletException, IOException {
			// TODO Auto-generated method stub
			System.out.println("------处理Get()请求------");

			PrintWriter out =  response.getWriter();
			out.println("<strong>Hello servlet</strong> <br>");
				
		}
		@Override
		protected void doPost(HttpServletRequest request, HttpServletResponse response)
				throws ServletException, IOException {
			// TODO Auto-generated method stub

			System.out.println("------处理Post()请求------");
			response.setContentType("text/html;charset=utf-8");
			PrintWriter out =  response.getWriter();
			out.println("<strong>Hello servlet.method:post</strong> <br>");
	
		}

	}


**web.xml的配置**

	<servlet>
	<servlet-name>HelloServlet</servlet-name>
	<servlet-class>servlet.HelloServlet</servlet-class>
	</servlet>
	<servlet-mapping>
	<servlet-name>HelloServlet</servlet-name>
	<url-pattern>/servlet/HelloServlet</url-pattern>
	</servlet-mapping>

将这段代码置于web-app标签内  
注册方式  








