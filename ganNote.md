# GAN笔记 #

## 判别器 ##

判别器的作用是判断一个模型生成的图像和真实图像比，有多逼真。它的基本结构就是如下图所示的卷积神经网络（Convolutional Neural Network，CNN）。对于 MNIST 数据集来说，模型输入是一个 28x28 像素的单通道图像。Sigmoid 函数的输出值在 0-1 之间，表示图像真实度的概率，其中 0 表示肯定是假的，1 表示肯定是真的。与典型的 CNN 结构相比，这里去掉了层之间的 max-pooling，而是采用了步进卷积来进行下采样。这里每个 CNN 层都以 LeakyReLU 为激活函数。而且为了防止过拟合和记忆效应，层之间的 dropout 值均被设置在 0.4-0.7 之间。具体在 Keras 中的实现代码如下



## source ##

- [不到 200 行代码，教你如何用 Keras 搭建生成对抗网络（GAN） ](http://www.leiphone.com/news/201703/Y5vnDSV9uIJIQzQm.html)
- [不要怂，就是GAN (生成式对抗网络) （一）： GAN 简介](http://www.cnblogs.com/Charles-Wan/p/6238033.html)