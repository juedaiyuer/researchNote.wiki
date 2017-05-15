# 会话 #

## 第一种模式 ##

>明确调用会话生成函数和关闭会话函数  

	>>> import tensorflow as tf
	>>> a=tf.constant([1.0,2.0],name='a')
	>>> b=tf.constant([2.0,3.0],name='b')
	>>> result=tf.add(a,b,name='add')
	>>> print result
	Tensor("add:0", shape=(2,), dtype=float32)
	# 创建一个会话
	sess=tf.Session()
	# 使用这个创建好的会话来得到关心的运算结果，比如调用sess.run(result)得到张量result的取值	
	>>> sess.run(result)
	array([ 3.,  5.], dtype=float32)
	# 关闭会话，释放资源
	>>> sess.close()

当程序异常退出时，关闭会话的函数可能就不会被执行从而导致资源泄漏，下一个会话模式

## 第二种模式 ##

通过Python的上下文管理器来使用会话  

	with tf.Session() as sess:
		sess.run(...)
	
不需要再调用close()函数来关闭会话，当上下文退出时会话关闭和资源释放自动完成


