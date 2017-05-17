# reshape #

矩阵的形态变换

	tf.reshape(tensor, shape, name=None) 


**shape参数为-1时**

x是一组图像的矩阵，50张，大小56×56,颜色通道1

	x_image = tf.reshape(x, [-1, 28, 28, 1])

那么第一个参数的大小视具体情况而定50×56×56×1/28/28
