# 循环神经网络 RNN #

RNN可以称得上是深度学习未来最有前景的工具之一。它在时间序列（比如语言文字，股票价格）的处理和预测上具有神功， 你想了解它的威力的根源吗？  

为什么RNN会有如此强大的效力？ 让我们从基础学起。首先， 要看RNN和对于图像等静态类变量处理立下神功的卷积网络CNN的结构区别来看， “循环”两个字，已经点出了RNN的核心特征， 即系统的输出会保留在网络里， 和系统下一刻的输入一起共同决定下一刻的输出。这就把动力学的本质体现了出来， 循环正对应动力学系统的反馈概念，可以刻画复杂的历史依赖。另一个角度看也符合著名的图灵机原理。 即此刻的状态包含上一刻的历史，又是下一刻变化的依据。 这其实包含了可编程神经网络的核心概念，即， 当你有一个未知的过程，但你可以测量到输入和输出， 你假设当这个过程通过RNN的时候，它是可以自己学会这样的输入输出规律的， 而且因此具有预测能力。 在这点上说， RNN是图灵完备的。  

![dl/rnn/rnn.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/rnn.png)

图： 图1即CNN的架构， 图2到5是RNN的几种基本玩法。图2是把单一输入转化为序列输出，例如把图像转化成一行文字。 图三是把序列输入转化为单个输出， 比如情感测试，测量一段话正面或负面的情绪。 图四是把序列转化为序列， 最典型的是机器翻译， 注意输入和输出的“时差”。 图5是无时差的序列到序列转化， 比如给一个录像中的每一帧贴标签。 图片来源 The unreasonable effective RNN。

我们用一段小巧的python代码让你重新理解下上述的原理  




![dl/rnn/RNN-rolled.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/RNN-rolled.png)

出于优化的考虑，目前循环神经网络无法做到真正的无限循环  

![dl/rnn/RNN-unrolled.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/RNN-unrolled.png)

循环神经网络可以被看成同一神经网络结构在时间序列上被复制多次的结果，这个被复制多次的结构被称之为循环体  




## source ##

- [循环神经网络——介绍](https://yjango.gitbooks.io/superorganism/content/%E9%80%92%E5%BD%92%E7%A5%9E%E7%BB%8F%E7%BD%91%E7%BB%9C.html)
- [TensorFlow深度学习笔记 循环神经网络实践](http://www.cnblogs.com/hellocwh/p/5626457.html)
- [The Unreasonable Effectiveness of Recurrent Neural Networks](http://karpathy.github.io/2015/05/21/rnn-effectiveness/)
- [循环神经网络(RNN, Recurrent Neural Networks)介绍](http://blog.csdn.net/heyongluoyao8/article/details/48636251)
- [Deep learning：四十九(RNN-RBM简单理解)](http://www.cnblogs.com/tornadomeet/p/3439503.html)
- [RNN介绍，较易懂](http://blog.csdn.net/prom1201/article/details/52221822)
- [Understanding LSTM Networks-colah's blog](http://colah.github.io/posts/2015-08-Understanding-LSTMs/) 已归档
- [循环神经网络RNN打开手册 许铁-巡洋舰科技](https://zhuanlan.zhihu.com/p/22930328)
