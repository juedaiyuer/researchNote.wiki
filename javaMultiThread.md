#java多线程笔记#

[java线程](https://app.yinxiang.com/shard/s8/res/e2b2e817-8394-47f2-b2ba-55dfa03a1a99/0.jpg)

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
