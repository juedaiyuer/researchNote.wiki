# 字词的向量表示 #

## 词向量 ##

　　自然语言理解的问题要转化为机器学习的问题，第一步肯定是要找一种方法把这些符号数学化。
　　NLP 中最直观，也是到目前为止最常用的词表示方法是 One-hot Representation，这种方法把每个词表示为一个很长的向量。这个向量的维度是词表大小，其中绝大多数元素为 0，只有一个维度的值为 1，这个维度就代表了当前的词。  
　　举个栗子，  
　　“话筒”表示为 [0 0 0 1 0 0 0 0 0 0 0 0 0 0 0 0 …]  
　　“麦克”表示为 [0 0 0 0 0 0 0 0 1 0 0 0 0 0 0 0 …]  
　　每个词都是茫茫 0 海中的一个 1。  


## source ##

- [Vector Representations of Words 极客学院wiki](http://wiki.jikexueyuan.com/project/tensorflow-zh/tutorials/word2vec.html)
- [Deep Learning in NLP （一）词向量和语言模型](http://licstar.net/archives/328)