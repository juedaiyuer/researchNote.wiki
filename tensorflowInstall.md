# tensorflow安装 #

Install pip (or pip3 for python3) if it is not already installed:

	# Ubuntu/Linux 64-bit
	$ sudo apt-get install python-pip python-dev

	sudo pip install tensorflow

安装成功后的提示

Successfully installed funcsigs-1.0.2 mock-2.0.0 pbr-1.10.0 protobuf-3.1.0 six-1.10.0 tensorflow-0.12.0

## 第一次运行 ##

进入python交互环境

	$python2

运行tensorflow的例子

    >>> import tensorflow as tf
    >>> hello = tf.constant('Hello, TensorFlow!')
    >>> sess = tf.Session()
    >>> sess.run(hello)
    Hello, TensorFlow!
    >>> a = tf.constant(10)
    >>> b = tf.constant(32)
    >>> sess.run(a+b)
    42
    >>>


## source ##

- [TensorFlow官方网站](https://www.tensorflow.org/get_started/os_setup#pip_installation)
- [tensorflow下载与安装 极客学院wiki](http://wiki.jikexueyuan.com/project/tensorflow-zh/get_started/os_setup.html)
