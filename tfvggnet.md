# TensorFlow实现VGGNet #

## 训练周期 ##

使用了4块Geforce GTX Titan GPU并行计算，速度比单块GPU快3.75倍，几乎没有太多性能损耗。  

每个网络耗时2-3周才能训练完。

## 实现代码 ##

构造VGG网络结构，并评测forward(inference)耗时和backward(training)耗时  

实现VGGNet-16,版本D  







## source ##

- TensorFlow实战 黄文坚 唐源
- [machrisaa/tensorflow-vgg](https://github.com/machrisaa/tensorflow-vgg)
