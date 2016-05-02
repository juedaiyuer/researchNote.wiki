#代理模式#

为其他对象提供一种代理以控制对这个对象的访问  
代理对象起中介作用,可去掉功能服务或增加额外的服务  


**远程代理**

Remote Proxy  
为不同地理的对象,提供局域网代表对象  

![远程代理](http://img.blog.csdn.net/20160502162018998)

**虚拟代理**

virtual Proxy  
根据需要将资源消耗很大的对象进行延迟真正需要的时候进行创建  


**保护代理**

权限控制  

**智能引用代理**

提供额外的服务  


两种实现方式  

1. 静态代理
2. 动态代理


**静态代理**

代理和被代理对象在代理之前是确定的,他们实现相同的接口或者继承相同的抽象类  


**汽车行驶**

	package proxyDemo;

	public interface Moveable {
		void move();
	}


	package proxyDemo;

	import java.util.Random;

	public class Car implements Moveable {
		
		@Override
		public void move() {
			long startTime = System.currentTimeMillis();
			System.out.println("汽车开始行驶");
			try {
				System.out.println("汽车行驶中");
				Thread.sleep(new Random().nextInt(1000)); //随即产生一个大于0小于1000的整数；用进程的例子模拟汽车行驶
				
			} catch (InterruptedException e) {		
				e.printStackTrace();
			}

			long endTime = System.currentTimeMillis();
			System.out.println("汽车结束行驶");
			System.out.println("汽车行驶时间:"+(endTime-startTime)+"ms");
		}

	}

**使用代理方式**

	import java.util.Random;

	public class Car implements Moveable {
		
		@Override
		public void move() {

			try {
				System.out.println("汽车行驶中");
				Thread.sleep(new Random().nextInt(10000));
			
			} catch (InterruptedException e) {		
				e.printStackTrace();
			}

		}

	}

	package proxyDemo;

	public class proxyCar extends Car {

		@Override
		public void move() {
			long startTime = System.currentTimeMillis();
			System.out.println("汽车开始行驶");
			super.move();
			long endTime = System.currentTimeMillis();
			System.out.println("汽车结束行驶");
			System.out.println("汽车行驶时间:"+(endTime-startTime)+"ms");
		}
	
	}


**二者的测试类**

	package proxyDemo;

	public class Test {

		public static void main(String[] args) {
	//		Car benz = new Car();
	//		benz.move();

			Moveable m = new proxyCar();
			m.move();
		
		}

	}










