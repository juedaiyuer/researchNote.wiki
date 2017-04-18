# lstm-GDLnotes的一个测试 #

为了解决消失的梯度问题，引入lstm-cell，增强model的记忆能力

    # Definition of the cell computation.
    def lstm_cell(i, o, state):
        """Create a LSTM cell. See e.g.: http://arxiv.org/pdf/1402.1128v1.pdf
        Note that in this formulation, we omit the various connections between the
        previous state and the gates."""
        input_gate = tf.sigmoid(tf.matmul(i, ix) + tf.matmul(o, im) + ib)
        forget_gate = tf.sigmoid(tf.matmul(i, fx) + tf.matmul(o, fm) + fb)
        update = tf.matmul(i, cx) + tf.matmul(o, cm) + cb
        state = forget_gate * state + input_gate * tf.tanh(update)
        output_gate = tf.sigmoid(tf.matmul(i, ox) + tf.matmul(o, om) + ob)
	return output_gate * tf.tanh(state), state

## source ##

- [TensorFlow深度学习笔记 循环神经网络实践](http://www.cnblogs.com/hellocwh/p/5626457.html)

所用到的github库

- [lstm.py](https://github.com/ahangchen/GDLnotes/blob/master/src/rnn/lstm.py)