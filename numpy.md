#Numpy笔记#

##安装##u

	pip install --user numpy scipy matplotlib ipython jupyter pandas sympy nose

	# Consider adding this at the end of your ~/.bashrc file
	export PATH="$PATH:/home/your_user/.local/bin"

##函数库的导入##

测试环境

	python2
	Python 2.7.6 (default, Jun 22 2015, 17:58:13) 

	import numpy as np


##创建##

多维数组对象ndarray  

ndarray是一个通用的同构数据多维容器  

array对象和list对象的区别是array对象的每一个元素都是数值，而list保存的是每个元素对象的指针  

	>>> a=np.array([1,2,3,4])
	>>> b=np.array([5,6,7,8])
	>>> c=np.array([[1,2,3,4],[4,5,6,7],[7,8,9,10]])

	>>> b
	array([5, 6, 7, 8])

	>>> c
	array([[ 1,  2,  3,  4],
		   [ 4,  5,  6,  7],
		   [ 7,  8,  9, 10]])
	

数组的大小可以通过其shape属性获得

	>>> a.shape
	(4,)

	>>> c.shape
	(3, 4)

修改数组的shape属性,只是改变每个轴的大小，数组元素在内存中的位置并没有改变
	
	c.shape=4,3

某个轴元素为-1时，将根据数组元素的个数自动计算此轴的长度

	>>> c.shape=2,-1
	>>> c
	array([[ 1,  2,  3,  4,  4,  5],
		   [ 6,  7,  7,  8,  9, 10]])

使用数组的reshape方法，可以创建一个改变了尺寸的新数组，原数组的shape保持不变
	
	>>> d=a.reshape((2,2))
	>>> d
	array([[1, 2],
		   [3, 4]])
	>>> a
	array([1, 2, 3, 4])

数组a和d其实共享数据存储内存区域，修改其中任意一个数组的元素，另一个也会改变

	array([1, 2, 3, 4])
	>>> a[1]=100
	>>> d
	array([[  1, 100],
		   [  3,   4]])

数组的元素类型可以通过dtype属性获得，可以通过dtype参数在创建时指定元素类型

	>>> np.array([[1, 2, 3, 4],[4, 5, 6, 7], [7, 8, 9, 10]], dtype=np.float)
	array([[  1.,   2.,   3.,   4.],
		   [  4.,   5.,   6.,   7.],
		   [  7.,   8.,   9.,  10.]])

	>>> np.array([[1, 2, 3, 4],[4, 5, 6, 7], [7, 8, 9, 10]], dtype=np.complex)
	array([[  1.+0.j,   2.+0.j,   3.+0.j,   4.+0.j],
		   [  4.+0.j,   5.+0.j,   6.+0.j,   7.+0.j],
		   [  7.+0.j,   8.+0.j,   9.+0.j,  10.+0.j]])


上面的代码先创建一个Python序列，然后通过array函数将其转为数组

类似于python的range函数，通过指定开始值，终值和步长来创建一维数组

	>>> np.arange(0,1,0.1)
	array([ 0. ,  0.1,  0.2,  0.3,  0.4,  0.5,  0.6,  0.7,  0.8,  0.9])

linspace函数通过指定开始值、终值和元素个数来创建一维数组
	
	>>> np.linspace(0, 1, 12)
	array([ 0.        ,  0.09090909,  0.18181818,  0.27272727,  0.36363636,
		    0.45454545,  0.54545455,  0.63636364,  0.72727273,  0.81818182,
		    0.90909091,  1.        ])


logspace函数和linspace类似，不过它创建等比数列，下面的例子产生1(10^0)到100(10^2)、有20个元素的等比数列:

	>>> np.logspace(0, 2, 20)
	array([   1.        ,    1.27427499,    1.62377674,    2.06913808,
		      2.6366509 ,    3.35981829,    4.2813324 ,    5.45559478,
		      6.95192796,    8.8586679 ,   11.28837892,   14.38449888,
		     18.32980711,   23.35721469,   29.76351442,   37.92690191,
		     48.32930239,   61.58482111,   78.47599704,  100.        ])

Python的字符串实际上是字节序列，每个字符占一个字节

>>> s="abcdefgh"

创建一个8bit的整数数组，得到的数组正好就是字符串中每个字符的ASCII编码

	>>> np.fromstring(s,dtype=np.int8)
	array([ 97,  98,  99, 100, 101, 102, 103, 104], dtype=int8)

如果从字符串s创建16bit的整数数组，那么两个相邻的字节就表示一个整数，把字节98和字节97当作一个16位的整数，它的值就是98*256+97 = 25185。可以看出内存中是以little endian(低位字节在前)方式保存数据的。

	>>> np.fromstring(s, dtype=np.int16)
	array([25185, 25699, 26213, 26727], dtype=int16)


创建九九乘法表

	>>> def func(i,j):
	...     return (i+1)*(j+1) 
	... 
	>>> a=np.fromfunction(func,(9,9))
	>>> a
	array([[  1.,   2.,   3.,   4.,   5.,   6.,   7.,   8.,   9.],
		   [  2.,   4.,   6.,   8.,  10.,  12.,  14.,  16.,  18.],
		   [  3.,   6.,   9.,  12.,  15.,  18.,  21.,  24.,  27.],
		   [  4.,   8.,  12.,  16.,  20.,  24.,  28.,  32.,  36.],
		   [  5.,  10.,  15.,  20.,  25.,  30.,  35.,  40.,  45.],
		   [  6.,  12.,  18.,  24.,  30.,  36.,  42.,  48.,  54.],
		   [  7.,  14.,  21.,  28.,  35.,  42.,  49.,  56.,  63.],
		   [  8.,  16.,  24.,  32.,  40.,  48.,  56.,  64.,  72.],
		   [  9.,  18.,  27.,  36.,  45.,  54.,  63.,  72.,  81.]])

zeors创建数组

	>>> np.zeros(10)
	array([ 0.,  0.,  0.,  0.,  0.,  0.,  0.,  0.,  0.,  0.])

	>>> np.zeros((3,6))
	array([[ 0.,  0.,  0.,  0.,  0.,  0.],
		   [ 0.,  0.,  0.,  0.,  0.,  0.],
		   [ 0.,  0.,  0.,  0.,  0.,  0.]])


empty

- [numpy.empty](https://docs.scipy.org/doc/numpy/reference/generated/numpy.empty.html)

产生随机数，创建新数组，只分配内存空间但不填充任何值

	>>> np.empty((2,3))
	array([[  0.00000000e+000,   6.88677313e-317,   4.71627160e-317],
		   [  6.93397412e-310,   0.00000000e+000,   0.00000000e+000]])


##数据类型##

	dtype	

直接映射到相应的机器表示  

双精度浮点型float,8字节，64位  

显示转换其dtype---astype

	>>> arr=np.array([1,2,3,4,5])
	>>> arr.dtype
	dtype('int64')
	>>> float_arr=arr.astype(np.float)
	>>> float_arr.dtype
	dtype('float64')


##数组和标量之间的运算##

矢量化

大小相等的数组之间的任何算数运算都会将运算应用到元素级

	>>> arr=np.array([[1.,2.,3.],[4.,5.,6.]])
	>>> arr
	array([[ 1.,  2.,  3.],
		   [ 4.,  5.,  6.]])
	>>> arr*arr
	array([[  1.,   4.,   9.],
		   [ 16.,  25.,  36.]])

数组与标量的算数运算也会将标量值传播到各个元素

	>>> 1/arr
	array([[ 1.        ,  0.5       ,  0.33333333],
		   [ 0.25      ,  0.2       ,  0.16666667]])

不同大小的数组之间的运算叫做广播（broadcasting）





---

##存取元素##

	>>> a=np.arange(10)
	>>> a[5]  #下标获取
	5

切片
	
	>>> a[3:5] #范围值获取大于等于3,小于5
	array([3, 4])

	>>> a[:5]  #大于等于0
	array([0, 1, 2, 3, 4])

	>>> a[0:-1] #从数组后往前数
	array([0, 1, 2, 3, 4, 5, 6, 7, 8])

将一个标量值赋值给一个切片，该值会自动传播到整个选区，数组切片是原始数组的视图

	>>> a[2:4] = 100,101 #修改元素的值

	>>> a[1:-1:2] #第三个参数表示步长
	array([1, 3, 5, 7])


	>>> a[::-1]  #整个数组头尾颠倒
	array([9, 8, 7, 6, 5, 4, 3, 2, 1, 0])

	>>> a[5:1:-1]  #小于等于5，大于1,倒序
	array([5, 4, 3, 2])

和Python的列表序列不同，通过下标范围获取的新的数组是原始数组的一个视图，和原始数组共享一个内存  

numpy设计的目的是处理大数据，将数据来回复制会产生何等的性能和内存问题，有别于复制数组数据的编程语言  

如果想要得到ndarray切片的一份副本而非视图，需要显式进行复制操作，譬如arr[5:8].copy()  


###使用整数序列###

不和原始数组共享数据空间


###使用布尔数组###

	>>> x=np.arange(5,0,-1)
	>>> x
	array([5, 4, 3, 2, 1])
	>>> x[np.array([True,False,True,False,False])]
	array([5, 3])

	x[[True, False, True, False, False]]

	>>> x[np.array([True, False, True, True])] #布尔数组长度不够时，不够的为false
	array([5, 3, 2])

	x[np.array([True, False, True, True])] = -1, -2, -3  #也可以修改元素


##多维数组##

	>>> arr=np.array([[1,2,3],[4,5,6],[7,8,9]])
	>>> arr[2]
	array([7, 8, 9])

	>>> arr[2,0]
	7
	>>> arr[2][0]
	7

##结构数组##

只要Numpy结构定义和C语言中的定义相同，Numpy可以很方便读取C语言的结构数组的二进制数据

	>>> import numpy as np
	>>> persontype = np.dtype({
	...     'names':['name', 'age', 'weight'],
	...     'formats':['S32','i', 'f']})
	>>> a = np.array([("Zhang",32,75.5),("Wang",24,65.2)],
	...     dtype=persontype)

S32：32个字节的字符串类型  
i:32bit的整数类型  
f:32bit的单精度浮点数类型  

	>>> a.dtype
	dtype([('name', 'S32'), ('age', '<i4'), ('weight', '<f4')])

|:忽视字节顺序  
<:低位字节在前,小端模式（little endian）  
>:高位字节在前,大端模式（big endian）  

可以获得结构元素的某个字段













##矩阵运算##





##source##

- [NumPy-快速处理数据](http://old.sebug.net/paper/books/scipydoc/numpy_intro.html)
- [SciPy.org](http://www.scipy.org/install.html)
- [Numpy User Guide Quickestart tutorial](https://docs.scipy.org/doc/numpy-dev/user/quickstart.html)
- [ndarray对象](http://hyry.dip.jp/tech/book/page/scipy/numpy_ndarray.html)
- 利用Python进行数据分析：第四章
- [NumPy v1.11 Manual](https://docs.scipy.org/doc/numpy/index.html)
