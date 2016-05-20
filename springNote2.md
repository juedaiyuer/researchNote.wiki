#spring笔记(二)#

##Bean容器初始化##

**两个基础包**

	org.springframework.beans
	org.springframework.context

1. BeanFactory提供配置结构和基本功能,加载并初始化Bean.
2. ApplicationContext保存了Bean对象,可以在Spring中广泛使用.

>applicationContext包含BeanFactory的所有功能  
BeanFactory加载后,如果Bean的某一个属性没有注入,第一次调用getBean方法才会抛出异常；  
而ApplicationContext则在初始化时,检查所依赖属性是否注入  




##生命周期##

>定义,初始化,使用,销毁

###初始化###

1. 实现org.springframework.beans.factory.InitializingBean接口,覆盖afterPropertiesSet方法

2. bean标签内init-method


###销毁###

1. 实现org.springframework.beans.factory.DisposableBean接口,覆盖destroy方法

2. bean标签内destroy-method

###配置全局默认初始化,销毁方法###

	xml文件

	default-init-method
	default-destroy-method


**创建顺序**

如果三者皆有的时候,它们之间的创建顺序:接口实现>标签内定义,同时全局默认方法没有它的事情  


##程序示例##

	package juedaiyuer;

	public class BeanLifeCycle{
	
	
		public void start() {
			System.out.println("Bean start .");
		}
	
		public void stop() {
			System.out.println("Bean stop.");
		}
	
	}

	
	
	


---

##source##

1. evernote-Spring IOC容器中实例化bean

