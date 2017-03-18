#可视化学习 TensorBoard#

TensorBoard 涉及到的运算，通常是在训练庞大的深度神经网络中出现的复杂而又难以理解的运算  

为了更方便 TensorFlow 程序的理解、调试与优化，用 TensorBoard 来展现你的 TensorFlow 图像，绘制图像生成的定量指标图以及附加数据  

## 数据序列化 ##

TensorBoard 通过读取 TensorFlow 的事件文件来运行。TensorFlow 的事件文件包括了你会在 TensorFlow 运行中涉及到的主要数据。下面是 TensorBoard 中汇总数据（Summary data）的大体生命周期  

首先，创建你想汇总数据的 TensorFlow 图，然后再选择你想在哪个节点进行汇总(summary)操作  

