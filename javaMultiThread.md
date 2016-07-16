#java多线程笔记#

![javaMultiThread](http://img.blog.csdn.net/20160716091701595)

##多线程##

**java.lang**

1. class thread
2. interface runnable


##创建线程##

###继承Thread类覆盖run方法###

	package test;

	public class testMultiThread {
		public static void main(String[] args){
			Demo d = new Demo();
			d.start();
			for(int i=0;i<60;i++){
				 System.out.println(Thread.currentThread().getName()+i);
			}
		}
	

	}

	class Demo extends Thread{
		public void run(){
		    for(int i=0;i<60;i++){
		        System.out.println(Thread.currentThread().getName()+i);
		    }
		}
	}

- 如果我们的类已经从一个类继承，则无法再继承Thread类


###实现Runnable接口###

	public class ThreadDemo2 {
		public static void main(String[] args){
		    Demo2 d =new Demo2();
		    Thread t = new Thread(d);
		    t.start();
		    for(int x=0;x<60;x++){
		        System.out.println(Thread.currentThread().getName()+x);
		    }
		}
	}
	class Demo2 implements Runnable{
		public void run(){
		    for(int x=0;x<60;x++){
		        System.out.println(Thread.currentThread().getName()+x);
		    }
		}
	}

- 实现Runnable接口方式，比较通用

##线程交互##

###争用条件Race Condition###

当多个线程同时共享访问同一数据（内存区域）时，每个线程都尝试操作该数据，从而导致数据被破坏（corrupted）,这种现象称为争用条件  

线程的交互：互斥与同步  

线程的同步是为了防止多个线程访问一个数据对象时，对数据造成的破坏  


###同步问题代码##

	package cn.thread;

	public class Foo {
		private int x = 100;

		public int getX() {
		    return x;
		}

		public int fix(int y) {
		    x = x - y;
		    return x;
		}
	}


	package cn.thread;

	public class MyRunnable implements Runnable {
		private Foo foo = new Foo();

		public static void main(String[] args) {
		    MyRunnable run = new MyRunnable();
		    Thread ta = new Thread(run, "Thread-A");
		    Thread tb = new Thread(run, "Thread-B");
		    ta.start();
		    tb.start();
		}

		public void run() {
		    for (int i = 0; i < 3; i++) {
		        this.fix(30);
		        try {
		            Thread.sleep(1);
		        } catch (InterruptedException e) {
		            e.printStackTrace();
		        }
		        System.out.println(Thread.currentThread().getName() + " : 当前foo对象的x值= " + foo.getX());
		    }
		}

		public int fix(int y) {
		    return foo.fix(y);
		}

	}

