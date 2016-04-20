#过滤器#

**过滤器的生命周期**

1. 实例化 Web.xml
2. 初始化 init()
3. 过滤 doFilter()
4. 销毁 destroy()

##demo##

使用JavaEE 5.0  

![myEclipse创建过滤器类](http://img.blog.csdn.net/20160420171219354)

选项中实现了过滤器接口.  

init() 过滤器的初始化方法,Web容器创建过滤器实例后将调用这个方法.这个方法可以读取web.xml文件中过滤器的参数  

doFilter() 当用户请求访问与过滤器相关联的URL时,Web容器将先调用该方法.FilterChain参数可以调用chain.doFilter方法,将请求传递给下一个过滤器(或者目标资源),或利用转发,重定向将请求转发到其它资源  

destroy() ...大多数情况用不到  


**web.xml的配置**

Design模块可以进行图形化操作  

![myEclips过滤器图形化配置](http://img.blog.csdn.net/20160420171444308)

![myEclipse过滤器映射图形化配置](http://img.blog.csdn.net/20160420172039247)

进行完配置之后,可以进行下面的程序测试


**过滤器启动顺序测试程序**

	package com.juedaiyuer.filter;

	import java.io.IOException;

	import javax.servlet.Filter;
	import javax.servlet.FilterChain;
	import javax.servlet.FilterConfig;
	import javax.servlet.ServletException;
	import javax.servlet.ServletRequest;
	import javax.servlet.ServletResponse;

	public class myFilter implements Filter {

		public void destroy() {
			// 刷一下存在感
			System.out.println("destroy");
		}

		public void doFilter(ServletRequest arg0, ServletResponse arg1,
				FilterChain arg2) throws IOException, ServletException {
			// TODO Auto-generated method stub
			System.out.println("start---doFilter");
			arg2.doFilter(arg0, arg1);
			System.out.println("end---doFilter");

		}

		public void init(FilterConfig arg0) throws ServletException {
			// TODO Auto-generated method stub
			System.out.println("init");

		}

	}


**多个过滤器**

服务器会按照web.xml中过滤器定义的先后顺序组装成一条链  



##分类##

图形化配置映射时,Dispatchers选项  





