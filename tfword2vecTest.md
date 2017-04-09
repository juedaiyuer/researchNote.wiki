# word2vec测试 #

初学者笔记，无论是否有基础，都能看懂的测试笔记  

直入主题，可以在 tensorflow/tensorflow/examples/tutorials/word2vec/word2vec_basic.py
查看到一个最简单的实现。这个基本的例子提供的代码可以完成下载一些数据，简单训练后展示结果。  

代码片段

    vocabulary = read_data(filename)
    print('Data size', len(vocabulary))

运行效果片段

	Data size 17005207


## 建立词典 ##

![dl/word2vec/712028-beca102c0d97bfaa.png.jpeg](https://github.com/juedaiyuer/my_images/blob/master/dl/word2vec/712028-beca102c0d97bfaa.png.jpeg)

vocabulary_size限制这个demo可以学习一共50000个不同的单词

    # Step 2: Build the dictionary and replace rare words with UNK token.
    vocabulary_size = 50000


    def build_dataset(words, n_words):
      """Process raw inputs into a dataset."""
      count = [['UNK', -1]]
      count.extend(collections.Counter(words).most_common(n_words - 1))
      dictionary = dict()
      for word, _ in count:
        """assign id to word"""
        dictionary[word] = len(dictionary)
      data = list()
      unk_count = 0
      for word in words:
        if word in dictionary:
          index = dictionary[word]
        else:
          index = 0  # dictionary['UNK']
          unk_count += 1
        data.append(index)
      count[0][1] = unk_count
      reversed_dictionary = dict(zip(dictionary.values(), dictionary.keys()))
      return data, count, dictionary, reversed_dictionary

    data, count, dictionary, reverse_dictionary = build_dataset(vocabulary,
                                                                vocabulary_size)
    del vocabulary  # Hint to reduce memory.
    print('Most common words (+UNK)', count[:5])
    print('Sample data', data[:10], [reverse_dictionary[i] for i in data[:10]])

    data_index = 0

### 代码注解 ###

获取出现单词出现的次数的列表，添加到count列表  

count的UNK(也就是unknown单词，即词频率少于一定数量的稀有词的代号  

	count = [['UNK', -1]]
    count.extend(collections.Counter(words).most_common(n_words - 1))

形成count后dictionary来自于对count里的词频进行整理，除去重复次数但换做排行顺序作为这个dict结构的key。单词本身即成为了dict结构的value  



现在我们的词汇文本变成了用数字编号替代的格式以及词汇表和逆词汇表。逆词汇只是编号为key,词汇为value。  

## 建立扫描器 ##

skip-gram model

目标单词，上下文;譬如（目标单词，左上下文），（目标单词，右上下文）

扫描器函数

	def generate_batch(batch_size, num_skips, skip_window):

batch_size是指一次扫描多少块，skip_window为左右上下文取词的长短，num_skips输入数字的重用次数。假设我们的扫描器先扫这大段文字的前8个单词，左右各取1个单词，重用次数为2次。我们就会观察到如下结果:

![dl/word2vec/712028-b2f6369819a63854.jpeg](https://github.com/juedaiyuer/my_images/blob/master/dl/word2vec/712028-b2f6369819a63854.jpeg)

现在通过上面一步，我们构造出了input和label，就可以进行监督学习

采用断言的方式进行条件判断，在错误条件下崩溃

    assert batch_size % num_skips == 0
    assert num_skips <= 2 * skip_window

## 简易版的word2vec ##

![dl/word2vec/word2vecdemo.jpeg](https://github.com/juedaiyuer/my_images/blob/master/dl/word2vec/word2vecdemo.jpeg)

常见的Softmax + Cross-Entropy



## source ##

- [tensorflow 0.10 word2vec 源码解析](http://blog.csdn.net/u012436149/article/details/52848013)
- [Tensorflow机器学习--图文理解Word2Vec](http://www.jianshu.com/p/f682066f0586) 简书 与狼同行
- [Python Tensorflow下的Word2Vec代码解释](http://blog.csdn.net/mydear_11000/article/details/52776307) 博主有相关的ml博文