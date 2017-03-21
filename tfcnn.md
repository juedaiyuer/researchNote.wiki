# tensorflow卷积神经网络 #

>（Convolutional Neural Network）CNN  

>配置和使用theano,cuda-convnet,cuda-convnet2  

>CNN是深度学习算法在图像处理领域的一个应用  

## 简介 ##

>20世纪60年代，Hubel和Wiesel在研究猫脑皮层中用于局部敏感和方向选择的神经元时发现其独特的网络结构可以有效地降低反馈神经网络的复杂性，继而提出了卷积神经网络（Convolutional Neural Networks-简称CNN）  

模式分类领域，该网络避免了对图像的复杂前期预处理，可以直接输入原始图像，应用广泛  

在图像处理中，往往把图像表示为像素的向量，1000×1000的图像，如果隐含层数目与输入层一样，那么输入层到隐含层的参数为10^12，参数太多。减少参数的方法如下：

### 局部感知 ###


### 参数共享 ###

隐含的原理则是：图像的一部分的统计特性与其他部分是一样的。这也意味着我们在这一部分学习的特征也能用在另一部分上，所以对于这个图像上的所有位置，我们都能使用同样的学习特征。

如下图所示，展示了一个33的卷积核在55的图像上做卷积的过程。每个卷积都是一种特征提取方式，就像一个筛子，将图像中符合条件（激活值越大越符合条件）的部分筛选出来

![dl/cnn/cnn.gif](https://github.com/juedaiyuer/my_images/blob/master/dl/cnn/cnn.gif)


## 卷积 ##





## source ##

- [tensorflow学习笔记五：mnist实例--卷积神经网络(CNN）](http://www.cnblogs.com/denny402/p/5853538.html)
- [基于tensorflow的MNIST手写字识别（一）--白话卷积神经网络模型](http://m.blog.csdn.net/article/details?id=50994598)
- [TensorFlow 深度学习笔记 卷积神经网络](http://www.cnblogs.com/hellocwh/p/5564568.html)
- [技术向：一文读懂卷积神经网络](http://www.36dsj.com/archives/24006)