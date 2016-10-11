#java队列Queue#

Queue接口与List、Set同一级别，都是继承了Collection接口。LinkedList实现了Queue接口。Queue接口窄化了对LinkedList的方法的访问权限（即在方法中的参数类型如果是Queue时，就完全只能访问Queue接口所定义的方法 了，而不能直接访问 LinkedList的非Queue的方法），以使得只有恰当的方法才可以使用。BlockingQueue 继承了Queue接口。

- 尾部入元素，头部出元素
- 先进先出



##使用##

	add			增加一个元索，如果队列已满，则抛出一个IIIegaISlabEepeplian异常
	remove  	移除并返回队列头部的元素，如果队列为空，则抛出一个NoSuchElementException异常
	element		返回队列头部的元素，如果队列为空，则抛出一个NoSuchElementException异常
	offer       添加一个元素并返回true，如果队列已满，则返回false
	poll        移除并返问队列头部的元素，如果队列为空，则返回null
	peek        返回队列头部的元素，如果队列为空，则返回null
	put         添加一个元素，如果队列满，则阻塞
	take        移除并返回队列头部的元素，如果队列为空，则阻塞





##source##

- [队列Queue---RUNOOB.COM](http://www.runoob.com/java/data-queue.html)
- [java中queue的使用](http://www.cnblogs.com/end/archive/2012/10/25/2738493.html)
