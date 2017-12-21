# tensorflow安装 #

## 1. pip安装 ##

终端使用以下的命令，来确保系统上所有的包都是新的
  sudo apt-get update
  sudo apt-get upgrade

Install pip (or pip3 for python3) if it is not already installed:

	# Ubuntu/Linux 64-bit
	$ sudo apt-get install python-pip python-dev

	sudo pip install tensorflow

安装成功后的提示

Successfully installed funcsigs-1.0.2 mock-2.0.0 pbr-1.10.0 protobuf-3.1.0 six-1.10.0 tensorflow-0.12.0

找到合适的安装包URL  

**当apt安装失败的时候，采用下面的方法**

脚本安装pip

    $ curl -O https://raw.github.com/pypa/pip/master/contrib/get-pip.py

    $ python get-pip.py


## 2. 源代码编译安装 ##

安装依赖的工具包：  

- JDK8 [安装方法](https://github.com/juedaiyuer/researchNote/wiki/jdk)
- Bazel



## 镜像 ##

- [TensorFlow 镜像使用帮助-清华大学开源软件镜像站](https://mirrors.tuna.tsinghua.edu.cn/help/tensorflow/)

![tensorflow/Screenshot from 2017-04-21 17:15:38.png](https://github.com/juedaiyuer/my_images/blob/master/tensorflow/Screenshot%20from%202017-04-21%2017:15:38.png)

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

## 查询当前的版本 ##

    # 注意是两个下划线
    >>> tf.__version__
    '1.0.1'

	# 存储位置
    >>> tf.__path__
	['/home/juedaiyuer/anaconda3/envs/pytf10/lib/python2.7/site-packages/tensorflow']


## source ##

- [TensorFlow官方网站](https://www.tensorflow.org/get_started/os_setup#pip_installation)
- [tensorflow下载与安装 极客学院wiki](http://wiki.jikexueyuan.com/project/tensorflow-zh/get_started/os_setup.html)
- [Python包管理工具——Pip](http://blog.csdn.net/olanlanxiari/article/details/48086917)
