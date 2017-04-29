# lstm #

## 1. 测试环境 ##

	>>> import tensorflow as tf
    >>> tf.__version__
    '0.12.0'

## 2. LSTM ##

Long Short Term网络，LSTM是一种特别的RNN，比标准的RNN在很多的任务上都表现得更好。几乎所有的令人振奋的关于RNN的结果都是通过LSTM达到的  

可以学习长期依赖信息

![rnn/42741-b9a16a53d58ca2b9.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/42741-b9a16a53d58ca2b9.png)

在上面的图例中，每一条黑线传输着一整个向量，从一个节点的输出到其他节点的输入。粉色的圈代表 pointwise 的操作，诸如向量的和，而黄色的矩阵就是学习到的神经网络层。合在一起的线表示向量的连接，分开的线表示内容被复制，然后分发到不同的位置  

## 3. LSTM的核心思想 ##

LSTM 的关键就是细胞状态，水平线在图上方贯穿运行。  

细胞状态类似于传送带。直接在整个链上运行，只有一些少量的线性交互。信息在上面流传保持不变会很容易。  

![dl/rnn/lstmCell.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/lstmCell.png)

LSTM 有通过精心设计的称作为“门”的结构来去除或者增加信息到细胞状态的能力。门是一种让信息选择式通过的方法。他们包含一个 sigmoid 神经网络层和一个 pointwise 乘法操作。  

**忘记门层**

在我们 LSTM 中的第一步是决定我们会从细胞状态中丢弃什么信息。这个决定通过一个称为忘记门层完成。该门会读取h(t-1)和x(t)，输出一个在0到1之间的数值给每个在细胞状态C(t-1)中的数字。1 表示“完全保留”，0 表示“完全舍弃”。  

![rnn/42741-96b387f711d1d12c.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/42741-96b387f711d1d12c.png)

**确定更新的信息**

![rnn/42741-7fa07e640593f930.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/42741-7fa07e640593f930.png)

**更新细胞状态**

![rnn/42741-7fa07e640593f930.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/42741-7fa07e640593f930.png)

**输出信息**

![dl/rnn/42741-4c9186bf786063d6.png](https://github.com/juedaiyuer/my_images/blob/master/dl/rnn/42741-4c9186bf786063d6.png)

## 4. LSTM的变体 ##


## 源代码 ##

- [roatienza/Deep-Learning-Experiments](https://github.com/roatienza/Deep-Learning-Experiments/blob/master/Experiments/Tensorflow/RNN/rnn_words.py)

---

    '''
    A Recurrent Neural Network (LSTM) implementation example using TensorFlow..
    Next word prediction after n_input words learned from text file.
    A story is automatically generated if the predicted word is fed back as input.
    Author: Rowel Atienza
    Project: https://github.com/roatienza/Deep-Learning-Experiments
    '''

    from __future__ import print_function

    import numpy as np
    import tensorflow as tf
    from tensorflow.contrib import rnn
    import random
    import collections
    import time

    start_time = time.time()
    def elapsed(sec):
        if sec<60:
            return str(sec) + " sec"
        elif sec<(60*60):
            return str(sec/60) + " min"
        else:
            return str(sec/(60*60)) + " hr"


    # Target log path
    logs_path = '/tmp/tensorflow/rnn_words'
    writer = tf.summary.FileWriter(logs_path)

    # Text file containing words for training
    training_file = 'belling_the_cat.txt'

    def read_data(fname):
        with open(fname) as f:
            content = f.readlines()
        content = [x.strip() for x in content]
        content = [content[i].split() for i in range(len(content))]
        content = np.array(content)
        content = np.reshape(content, [-1, ])
        return content

    training_data = read_data(training_file)
    print("Loaded training data...")

    def build_dataset(words):
        count = collections.Counter(words).most_common()
        dictionary = dict()
        for word, _ in count:
            dictionary[word] = len(dictionary)
        reverse_dictionary = dict(zip(dictionary.values(), dictionary.keys()))
        return dictionary, reverse_dictionary

    dictionary, reverse_dictionary = build_dataset(training_data)
    vocab_size = len(dictionary)

    # Parameters
    learning_rate = 0.001
    training_iters = 50000
    display_step = 1000
    n_input = 3

    # number of units in RNN cell
    n_hidden = 512

    # tf Graph input
    x = tf.placeholder("float", [None, n_input, 1])
    y = tf.placeholder("float", [None, vocab_size])

    # RNN output node weights and biases
    weights = {
        'out': tf.Variable(tf.random_normal([n_hidden, vocab_size]))
    }
    biases = {
        'out': tf.Variable(tf.random_normal([vocab_size]))
    }

    def RNN(x, weights, biases):

        # reshape to [1, n_input]
        x = tf.reshape(x, [-1, n_input])

        # Generate a n_input-element sequence of inputs
        # (eg. [had] [a] [general] -> [20] [6] [33])
        x = tf.split(x,n_input,1)

        # 2-layer LSTM, each layer has n_hidden units.
        # Average Accuracy= 95.20% at 50k iter
        rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])

        # 1-layer LSTM with n_hidden units but with lower accuracy.
        # Average Accuracy= 90.60% 50k iter
        # Uncomment line below to test but comment out the 2-layer rnn.MultiRNNCell above
        # rnn_cell = rnn.BasicLSTMCell(n_hidden)

        # generate prediction
        outputs, states = rnn.static_rnn(rnn_cell, x, dtype=tf.float32)

        # there are n_input outputs but
        # we only want the last output
        return tf.matmul(outputs[-1], weights['out']) + biases['out']

    pred = RNN(x, weights, biases)

    # Loss and optimizer
    cost = tf.reduce_mean(tf.nn.softmax_cross_entropy_with_logits(logits=pred, labels=y))
    optimizer = tf.train.RMSPropOptimizer(learning_rate=learning_rate).minimize(cost)

    # Model evaluation
    correct_pred = tf.equal(tf.argmax(pred,1), tf.argmax(y,1))
    accuracy = tf.reduce_mean(tf.cast(correct_pred, tf.float32))

    # Initializing the variables
    init = tf.global_variables_initializer()

    # Launch the graph
    with tf.Session() as session:
        session.run(init)
        step = 0
        offset = random.randint(0,n_input+1)
        end_offset = n_input + 1
        acc_total = 0
        loss_total = 0

        writer.add_graph(session.graph)

        while step < training_iters:
            # Generate a minibatch. Add some randomness on selection process.
            if offset > (len(training_data)-end_offset):
                offset = random.randint(0, n_input+1)

            symbols_in_keys = [ [dictionary[ str(training_data[i])]] for i in range(offset, offset+n_input) ]
            symbols_in_keys = np.reshape(np.array(symbols_in_keys), [-1, n_input, 1])

            symbols_out_onehot = np.zeros([vocab_size], dtype=float)
            symbols_out_onehot[dictionary[str(training_data[offset+n_input])]] = 1.0
            symbols_out_onehot = np.reshape(symbols_out_onehot,[1,-1])

            _, acc, loss, onehot_pred = session.run([optimizer, accuracy, cost, pred], \
                                                    feed_dict={x: symbols_in_keys, y: symbols_out_onehot})
            loss_total += loss
            acc_total += acc
            if (step+1) % display_step == 0:
                print("Iter= " + str(step+1) + ", Average Loss= " + \
                      "{:.6f}".format(loss_total/display_step) + ", Average Accuracy= " + \
                      "{:.2f}%".format(100*acc_total/display_step))
                acc_total = 0
                loss_total = 0
                symbols_in = [training_data[i] for i in range(offset, offset + n_input)]
                symbols_out = training_data[offset + n_input]
                symbols_out_pred = reverse_dictionary[int(tf.argmax(onehot_pred, 1).eval())]
                print("%s - [%s] vs [%s]" % (symbols_in,symbols_out,symbols_out_pred))
            step += 1
            offset += (n_input+1)
        print("Optimization Finished!")
        print("Elapsed time: ", elapsed(time.time() - start_time))
        print("Run on command line.")
        print("\ttensorboard --logdir=%s" % (logs_path))
        print("Point your web browser to: http://localhost:6006/")
        while True:
            prompt = "%s words: " % n_input
            sentence = input(prompt)
            sentence = sentence.strip()
            words = sentence.split(' ')
            if len(words) != n_input:
                continue
            try:
                symbols_in_keys = [dictionary[str(words[i])] for i in range(len(words))]
                for i in range(32):
                    keys = np.reshape(np.array(symbols_in_keys), [-1, n_input, 1])
                    onehot_pred = session.run(pred, feed_dict={x: keys})
                    onehot_pred_index = int(tf.argmax(onehot_pred, 1).eval())
                    sentence = "%s %s" % (sentence,reverse_dictionary[onehot_pred_index])
                    symbols_in_keys = symbols_in_keys[1:]
                    symbols_in_keys.append(onehot_pred_index)
                print(sentence)
            except:
    print("Word not in dictionary")

## 代码解析 ##

如果我们将文本中的 3 个符号以正确的序列输入 LSTM，以 1 个标记了的符号作为输出，最终神经网络将学会正确地预测下一个符号（Figure1）。

![tensorflow/lstm.png](https://github.com/juedaiyuer/my_images/blob/master/tensorflow/lstm.png)

## source ##

- [roatienza/Deep-Learning-Experiments](https://github.com/roatienza/Deep-Learning-Experiments/blob/master/Experiments/Tensorflow/RNN/rnn_words.py)
- 教程 | 一个基于TensorFlow的简单故事生成案例：带你了解LSTM  (为知笔记已归档)
- Goodfellow et.al.《深度学习》一书第十章:http://www.deeplearningbook.org/
- [[译] 理解 LSTM 网络](http://www.jianshu.com/p/9dc9f41f0b29)
- [TensorFlow深度学习笔记 循环神经网络实践](http://www.cnblogs.com/hellocwh/p/5626457.html)
