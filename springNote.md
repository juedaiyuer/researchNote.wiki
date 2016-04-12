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


**spring的Bean配置**

*XML配置*

    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
            xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
            xmlns:context="http://www.springframework.org/schema/context"
            xmlns:tx="http://www.springframework.org/schema/tx"
            xsi:schemaLocation="http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans-2.5.xsd
                    http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context-2.5.xsd
                    http://www.springframework.org/schema/tx http://www.springframework.org/schema/tx/spring-tx-2.5.xsd">

        <bean id="userDaoImpl" class = "sample.spring.ioc.UserDaoImpl"/>
    </beans>

**Bean的配置项**

bean id="类名" class="位置(包名.类名)"  
id:标识该bean的名称,通过factory.getBean("id")来获得实例  
class:该bean的类路径  
Singleton:默认为true,单实例模式.如果是false,即原型模式,每一次获取都是一个新的实例  
Init-method:在bean实例化后要调用的方法(已定义好)  
Destroy-method:bean从容器里删除之前要调用的方法  


*注解配置*

**单元测试**

下载junit-*.jar并引入工程  


##Eclipse中spring的配置##

project-properties:  

Java Build Path选项中加入相依赖的jar文件

---

source:

1. imooc
2. spring2.0技术手册

