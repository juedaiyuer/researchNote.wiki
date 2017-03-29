# keras模型 #

## 1. Sequential模型接口 ##

Sequential是多个网络层的线性堆叠  

### 1.1构造方法 ###

#### 传递list ####

可以通过向Sequential模型传递一个layer的list来构造该模型：

    from keras.models import Sequential
    from keras.layers import Dense, Activation

    model = Sequential([
    Dense(32, input_dim=784),
    Activation('relu'),
    Dense(10),
    Activation('softmax'),
    ])

#### add方法 ####

    model = Sequential()
    model.add(Dense(32, input_dim=784))
    model.add(Activation('relu'))

### 1.2 指定输入数据的shape ###

模型需要知道输入数据的shape，因此，Sequential的第一层需要接受一个关于输入数据shape的参数，后面的各个层则可以自动的推导出中间数据的shape，因此不需要为每个层都指定这个参数。

### 1.3 Merge层 ###




## 模型的方法 ##


### compile ###

	compile(self, optimizer, loss, metrics=[], sample_weight_mode=None)

编译用来配置模型的学习过程，其参数有

- optimizer 优化器
- loss 目标函数
- metrics 性能评估 列表，包含评估模型在训练和测试时的网络性能的指标，典型用法是metrics=['accuracy']


### fit ###

    fit(self, x, y, batch_size=32, nb_epoch=10, verbose=1, callbacks=[], validation_split=0.0, validation_data=None, shuffle=True, class_weight=None, sample_weight=None)

本函数将模型训练nb_epoch轮，其参数：

- x：输入数据。如果模型只有一个输入，那么x的类型是numpy array，如果模型有多个输入，那么x的类型应当为list，list的元素是对应于各个输入的numpy array
- y：标签，numpy array
- batch_size：整数，指定进行梯度下降时每个batch包含的样本数。训练时一个batch的样本会被计算一次梯度下降，使目标函数优化一步。
- nb_epoch：整数，训练的轮数，训练数据将会被遍历nb_epoch次。Keras中nb开头的变量均为"number of"的意思
- verbose：日志显示，0为不在标准输出流输出日志信息，1为输出进度条记录，2为每个epoch输出一行记录
- callbacks：list，其中的元素是keras.callbacks.Callback的对象。这个list中的回调函数将会在训练过程中的适当时机被调用，参考回调函数
- validation_split：0~1之间的浮点数，用来指定训练集的一定比例数据作为验证集。验证集将不参与训练，并在每个epoch结束后测试的模型的指标，如损失函数、精确度等。
- validation_data：形式为（X，y）的tuple，是指定的验证集。此参数将覆盖validation_spilt。
- shuffle：布尔值或字符串，一般为布尔值，表示是否在训练过程中随机打乱输入样本的顺序。若为字符串“batch”，则是用来处理HDF5数据的特殊情况，它将在batch内部将数据打乱。

    class_weight：字典，将不同的类别映射为不同的权值，该参数用来在训练过程中调整损失函数（只能用于训练）

    sample_weight：权值的numpy array，用于在训练时调整损失函数（仅用于训练）。可以传递一个1D的与样本等长的向量用于对样本进行1对1的加权，或者在面对时序数据时，传递一个的形式为（samples，sequence_length）的矩阵来为每个时间步上的样本赋不同的权。这种情况下请确定在编译模型时添加了sample_weight_mode='temporal'。

fit函数返回一个History的对象，其History.history属性记录了损失函数和其他指标的数值随epoch变化的情况，如果有验证集的话，也包含了验证集的这些指标变化情况


    model.summary()：打印出模型概况
    model.get_config():返回包含模型配置信息的Python字典。模型也可以从它的config信息中重构回去


    config = model.get_config()
    model = Model.from_config(config)
    # or, for Sequential
    model = Sequential.from_config(config)




    model.get_weights()：返回模型权重张量的列表，类型为numpy array

    model.set_weights()：从numpy array里将权重载入给模型，要求数组具有与model.get_weights()相同的形状。

    model.to_json：返回代表模型的JSON字符串，仅包含网络结构，不包含权值。可以从JSON字符串中重构原模型：

    from models import model_from_json

    json_string = model.to_json()
    model = model_from_json(json_string)


    model.to_yaml：与model.to_json类似，同样可以从产生的YAML字符串中重构模型

    from models import model_from_yaml

    yaml_string = model.to_yaml()
    model = model_from_yaml(yaml_string)

    model.save_weights(filepath)：将模型权重保存到指定路径，文件类型是HDF5（后缀是.h5）

    model.load_weights(filepath, by_name=False)：从HDF5文件中加载权重到当前模型中, 默认情况下模型的结构将保持不变。如果想将权重载入不同的模型（有些层相同）中，则设置by_name=True，只有名字匹配的层才会载入权重


## 模型保存 ##

使用model.save（filepath）将Keras模型和权重保存在一个HDF5文件中，该文件将包含：

- 模型的结构，以便重构该模型
- 模型的权重
- 训练配置（损失函数，优化器等）
- 优化器的状态，以便于从上次训练中断的地方开始

使用keras.models.load_model(filepath)来重新实例化你的模型，如果文件中存储了训练配置的话，该函数还会同时完成模型的编译  

比如keras的入门程序示例，可以将模型存储起来。将下面的代码添加到mnist_cnn.py程序的最后一行  

Tips:需要h5py

	model.save("/home/juedaiyuer/Downloads/MNIST_data/model/mnist_model")




## source ##

- [keras中文文档 关于keras模型](http://keras-cn.readthedocs.io/en/latest/models/about_model/http://keras-cn.readthedocs.io/en/latest/models/about_model/)
- [Sequential模型接口](http://keras-cn.readthedocs.io/en/latest/models/sequential/)