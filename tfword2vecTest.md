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

    # Step 2: Build the dictionary and replace rare words with UNK token.
    vocabulary_size = 50000


    def build_dataset(words, n_words):
      """Process raw inputs into a dataset."""
      count = [['UNK', -1]]
      count.extend(collections.Counter(words).most_common(n_words - 1))
      dictionary = dict()
      for word, _ in count:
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

获取出现单词出现的次数的列表，添加到counter列表上

	count = [['UNK', -1]]
    count.extend(collections.Counter(words).most_common(n_words - 1))