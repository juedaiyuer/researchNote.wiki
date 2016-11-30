#matplotlib#

##安装python-dev##

安装这个包，以后安装各种python扩展包，可以省很多事情

	sudo apt-get install python-dev


##使用apt-get安装##

	sudo apt-get install python-numpy
	sudo apt-get install python-scipy
	sudo apt-get install python-matplotlib


##使用pip安装##

需要安装编译所需库

	sudo apt-get build-dep python-numpy
	sudo apt-get build-dep python-scipy

---


[matplotlib](http://matplotlib.org/)  

[Gallery页面](http://matplotlib.org/gallery.html)中有上百幅缩略图，打开之后都有源程序，需要绘制某种类型的图，copy一下  


##简单的例子##

	import numpy as np
	import matplotlib.pyplot as plt

	x = np.linspace(0, 10, 1000)
	y = np.sin(x)
	z = np.cos(x**2)

	plt.figure(figsize=(8,4))
	plt.plot(x,y,label="$sin(x)$",color="red",linewidth=2)
	plt.plot(x,z,"b--",label="$cos(x^2)$")
	plt.xlabel("Time(s)")
	plt.ylabel("Volt")
	plt.title("PyPlot First Example")
	plt.ylim(-1.2,1.2)
	plt.legend()
	plt.show()

matplotlib中的快速绘图的函数库载入

	import matplotlib.pyplot as plt

##Figure的Subplot##

matplotlib的图像都位于Figure对象中  

	fig=plt.figure()
	ax1=fig.add_subplot(2,2,1)
	ax2=fig.add_subplot(2,2,2)
	ax3=fig.add_subplot(2,2,3)
	plt.show()

![matplotlibDemo](https://github.com/juedaiyuer/my_images/blob/master/python/matplotlibDemo.png)

发出一条绘图命令，matplotlib就会在最后一个用过的subplot上进行绘制，如果没有则会创建一个

	from numpy.random import randn
	plt.plot(randn(50).cumsum(),'k--')

![matplotlibDemo1](https://github.com/juedaiyuer/my_images/blob/master/python/matplotlibDemo1.png)

k--是一个线型选项，绘制黑色虚线图

	_=ax1.hist(randn(100),bins=20,color='k',alpha=0.3)
	ax2.scatter(np.arange(30),np.arange(30)+3*randn(30))

![matplotlibDemo2](https://github.com/juedaiyuer/my_images/blob/master/python/matplotlibDemo2.png)


##调整subplot周围的间距##

Figure的subplots_adjust方法可以轻而易举地修改间距，它也是顶级函数

wspace和hspace用于控制宽度和高度的百分比，可以用做subplot之间的间距


##颜色，标记和线型##






##Figure选项##

figsize，确保当图片保存到磁盘时具有一定的大小和纵横比















