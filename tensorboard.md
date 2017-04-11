# 可视化学习 TensorBoard #

## 实际测试 ##

**mnist_with_summaries.py: Tensorboard训练过程可视化**

首先，编译运行代码  

运行tensorboard,logdir取决于mnist_with_summaries.py代码中的--log_dir

	$ tensorboard --logdir=/tmp/tensorflow/mnist/logs/mnist_with_summaries

运行会有这样的提示

    Starting TensorBoard 39 on port 6006
    (You can navigate to http://127.0.1.1:6006)

![dl/mnist/mnist_with_summaries.png](https://github.com/juedaiyuer/my_images/blob/master/dl/mnist/mnist_with_summaries.png)


## 简介 ##


TensorBoard 涉及到的运算，通常是在训练庞大的深度神经网络中出现的复杂而又难以理解的运算  

为了更方便TensorFlow程序的理解、调试与优化，用TensorBoard来展现你的TensorFlow图像，绘制图像生成的定量指标图以及附加数据  

## 数据序列化 ##

TensorBoard通过读取TensorFlow的事件文件来运行。TensorFlow的事件文件包括了你会在TensorFlow运行中涉及到的主要数据。下面是TensorBoard中汇总数据（Summary data）的大体生命周期  

首先，创建你想汇总数据的 TensorFlow 图，然后再选择你想在哪个节点进行汇总(summary)操作  

## 图表可视化 ##

## 查看可视化结果 ##

	tensorboard --logdir=yourlog