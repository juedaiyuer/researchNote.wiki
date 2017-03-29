# keras模型 #

## Sequential模型接口 ##

Sequential是多个网络层的线性堆叠


## 模型的方法 ##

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

比如keras的入门程序示例，可以将模型存储起来。将下面的代码添加到mnist_cnn.py程序的最后

	model.save("/home/juedaiyuer/Downloads/MNIST_data/model/mnist_model")

## source ##

- [keras中文文档 关于keras模型](http://keras-cn.readthedocs.io/en/latest/models/about_model/http://keras-cn.readthedocs.io/en/latest/models/about_model/)