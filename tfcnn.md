# tensorflow卷积神经网络 #

>（Convolutional Neural Network）CNN  

>配置和使用theano,cuda-convnet,cuda-convnet2  

>CNN是深度学习算法在图像处理领域的一个应用  

**大家应该知道大名鼎鼎的傅里叶变换，即一个波形，可以有不同的正弦函数和余弦函数进行叠加完成，卷积神经网络也是一样，可以认为一张图片是由各种不同特征的图片叠加而成的，所以它的作用是用来提取特定的特征**

## 神经网络 ##

神经网络的每个单元如下：

![dl/singleneural.png](https://github.com/juedaiyuer/my_images/blob/master/dl/singleneural.png)

对应的公式

![dl/singleneuralfunc.png](https://github.com/juedaiyuer/my_images/blob/master/dl/singleneuralfunc.png)

其中，该单元也可以被称作是Logistic回归模型。当将多个单元组合起来并具有分层结构时，就形成了神经网络模型。下图展示了一个具有一个隐含层的神经网络

![dl/neuralnetwork.png](https://github.com/juedaiyuer/my_images/blob/master/dl/neuralnetwork.png)

对应的公式如下

![dl/neuralnetworkfunc.png](https://github.com/juedaiyuer/my_images/blob/master/dl/neuralnetworkfunc.png)

可以拓展到多个隐含层  

神经网络的训练方法也同Logistic类似，不过由于其多层性，还需要利用链式求导法则对隐含层的节点进行求导，即梯度下降+链式求导法则，专业名称为反向传播  



## 简介 ##

>20世纪60年代，Hubel和Wiesel在研究猫脑皮层中用于局部敏感和方向选择的神经元时发现其独特的网络结构可以有效地降低反馈神经网络的复杂性，继而提出了卷积神经网络（Convolutional Neural Networks-简称CNN）  

模式分类领域，该网络避免了对图像的复杂前期预处理，可以直接输入原始图像，应用广泛  

## 卷积神经网络 ##

### 全连接 ###

![dl/cnn/1365562155_9356.jpg](https://github.com/juedaiyuer/my_images/blob/master/dl/cnn/1365562155_9356.jpg)

在图像处理中，往往把图像表示为像素的向量，比如一个1000×1000的图像，可以表示为一个1000000的向量。在上一节中提到的神经网络中，如果隐含层数目与输入层一样，即也是1000000时，那么输入层到隐含层的参数数据为1000000×1000000=10^12，这样就太多了，基本没法训练。所以图像处理要想练成神经网络大法，必先减少参数加快速度。减少参数的方法如下：

### 局部感知 ###

图左：如果我们有1000x1000像素的图像，有1百万个隐层神经元，那么他们全连接的话（每个隐层神经元都连接图像的每一个像素点），就有1000x1000x1000000=10^12 个连接，也就是 10^12 个权值参数。然而图像的空间联系是局部的，就像人是通过一个局部的感受野去感受外界图像一样，每一个神经元都不需要对全局图像做感受，每个神经元只感受局部的图像区域，然后在更高层，将这些感受不同局部的神经元综合起来就可以得到全局的信息了。这样，我们就可以减少连接的数目，也就是减少神经网络需要训练的权值参数的个数了。如下图右：假如局部感受野是10x10，隐层每个感受野只需要和这10x10的局部图像相连接，所以1百万个隐层神经元就只有一亿个连接，即10^8个参数，其实就相当于卷积操作。比原来减少了四个0（数量级），这样训练起来就没那么费力了，但还是感觉很多的啊，那还有啥办法没？

### 参数共享 ###

上面的操作虽然减少了参数，但是参数仍是过多，于是启动了CNN的第二级神器-**权值共享**  

在上面的局部连接中，每个神经元都对应100个参数，一共1000000（1000×1000）个神经元，如果这1000000个神经元的100个参数都是相等的，那么参数数目就变为100了。  

隐含的原理则是：图像的一部分的统计特性与其他部分是一样的。这也意味着我们在这一部分学习的特征也能用在另一部分上，所以对于这个图像上的所有位置，我们都能使用同样的学习特征。

如下图所示，展示了一个33的卷积核在55的图像上做卷积的过程。每个卷积都是一种特征提取方式，就像一个筛子，将图像中符合条件（激活值越大越符合条件）的部分筛选出来

![dl/cnn/cnn.gif](https://github.com/juedaiyuer/my_images/blob/master/dl/cnn/cnn.gif)

黄色部分矩阵就是我们的过滤器，用来提取特征（滤波器或者卷积核），让卷积核在输入矩阵进行从左到右，从上到下滑动

#### 卷积 ####

上面描述，卷积可以理解为一个过滤器，用于提取特征


#### 卷积的边界处理-padding ####

上图的右图convolved feature,卷积后的矩阵只有3×3,比原来的图片要小，因为边界没有了，需要考虑这个边界的问题；tensorflow中的conv2d的'padding'参数可以设为两个值SAME，VALID  

对输入的矩阵，包裹n层0，然后再进行卷积，求n值：

- FULL FULL: edge_row = kernel_row - 1;   edge_cols = kernel_cols - 1
- SAME: edge_row = (kernel_row - 1) / 2;   edge_cols = (kernel_cols - 1) / 2
- VALID:edge_row = edge_cols = 0


### 多卷积核 ###

上面所述只有100个参数时，表明只有1个100×100的卷积核，显然，特征提取是不充分的。  

多个滤波器得到对图像的不同特征的放映，称之为Feature Map.  

比如100个卷积核×每种卷积核共享100个参数=100×100=10K，也就是1万个参数  

在实际应用中，往往使用多层卷积，然后再使用全连接层进行训练，多层卷积的目的是一层卷积学到的特征往往是局部的，层数越高，学到的特征就越全局化。  

![dl/cnn/1365562217_2880.jpg](https://github.com/juedaiyuer/my_images/blob/master/dl/cnn/1365562217_2880.jpg)

### Down-pooling ###

- [池化](http://deeplearning.stanford.edu/wiki/index.php/%E6%B1%A0%E5%8C%96)

>池化：空间或特征类型的聚合  

下图显示池化如何应用于一个图像的四块不重合区域  

![dl/cnn/downpool.gif](https://github.com/juedaiyuer/my_images/blob/master/dl/cnn/downpool.gif)

在通过卷积获得了特征 (features) 之后，下一步我们希望利用这些特征去做分类。理论上讲，人们可以用所有提取得到的特征去训练分类器，例如softmax分类器，但这样做面临计算量的挑战  

例如：对于一个 96X96 像素的图像，假设我们已经学习得到了400个定义在8X8输入上的特征，每一个特征和图像卷积都会得到一个(96−8+1)*(96−8+1)=7921维的卷积特征，由于有400个特征，所以每个样例 (example) 都会得到一个892*400 = 3,168,400维的卷积特征向量。学习一个拥有超过3百万特征输入的分类器十分不便，并且容易出现过拟合 (over-fitting)。  

池化分为两种  

1. 最大池化，在选中区域中找最大的值作为抽样后的值
2. 平均值池化，把选中的区域中的平均值作为抽样后的值，这样做的，原因是为了后面全连接的时候减少连接数




### 多层卷积 ###

在实际应用中，往往使用多层卷积，然后再使用全连接层进行训练，多层卷积的目的是一层卷积学到的特征往往是局部的，层数越高，学到的特征就越全局化  



## LeNet-5 ##

![dl/cnn/20160327231042772.jpeg](https://github.com/juedaiyuer/my_images/blob/master/dl/cnn/20160327231042772.jpeg)

- [详细解释CNN卷积神经网络各层的参数和链接个数的计算](http://blog.csdn.net/dcxhun3/article/details/46878999)

**C1层**

C1层是一个卷积层，由6个特征图Feature Map构成。特征图中每个神经元与输入为5×5的邻域相连(5×5 为局部野的大小)。特征图的大小为28×28，这样能防止输入的连接掉到边界之外（32-5+1=28）。C1有156个可训练参数（每个滤波器5×5=25个unit参数和一个bias参数，一共6个滤波器，共(5*5+1)×6=156个参数），共156×(28×28)[这里的28×28为隐藏层神经元的个数]=122304个连接。


## source ##

- [tensorflow学习笔记五：mnist实例--卷积神经网络(CNN）](http://www.cnblogs.com/denny402/p/5853538.html)
- [基于tensorflow的MNIST手写字识别（一）--白话卷积神经网络模型](http://m.blog.csdn.net/article/details?id=50994598)
- [TensorFlow 深度学习笔记 卷积神经网络](http://www.cnblogs.com/hellocwh/p/5564568.html)
- [技术向：一文读懂卷积神经网络](http://www.36dsj.com/archives/24006)
- [了解CNN这一篇就够了：卷积神经网络技术及发展](http://news.hexun.com/2016-08-08/185382572.html)
- [Deep Learning（深度学习）学习笔记整理系列之（七）](http://blog.csdn.net/zouxy09/article/details/8781543/)
- [UFLDL教程](http://deeplearning.stanford.edu/wiki/index.php/UFLDL%E6%95%99%E7%A8%8B)
- [神经网络浅讲：从神经元到深度学习](http://www.cnblogs.com/subconscious/p/5058741.html)