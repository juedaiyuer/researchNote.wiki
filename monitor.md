#监听器#

**web监听器**

客户端请求  
服务端操作  

ServletContext(application)  
HttpSession(session)  
ServletRequest(request)  

servlet规范中定义的一种特殊类  
用于监听servletcontext,httpsession,servletRequest等域对象的创建与销毁事件   
用于监听域对象的属性发生修改的事件  
在事件发生前后做一些处理  


**用途**

1. 统计在线人数和在线用户
2. 统计启动时加载初始化信息
3. 统计网站访问量
4. 跟spring结合 


**第一个监听器**

##步骤##

1. 创建一个实现监听器借口的类
2. 配置web.xml进行注册 

![创建监听器的一个类](http://img.blog.csdn.net/20160424183353008)

![web.xml的配置](http://img.blog.csdn.net/20160424183647301)







