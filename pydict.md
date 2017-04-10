# python字典 #

字典是另一种可变容器模型，且可存储任意类型对象。  

字典的每个键值(key=>value)对用冒号(:)分割，每个对之间用逗号(,)分割，整个字典包括在花括号({})中 ,格式如下所示：  

	d = {key1 : value1, key2 : value2 }

len(dict) 长度，存储对象的数量

dict接受zip返回的列表；zip接受一系列可迭代对象作为参数，将对象中对应的元素打包成一个个tuple（元组），然后返回由这些tuples组成的list（列表）

    >>> d=dict(zip(['name','age'],['rose','21']))
    >>> d
    {'age': '21', 'name': 'rose'}

## 反转字典 ##

结合使用zip( )和dict( )可以很方便的反转字典（交换键值对的位置），示例如下：

    >>> d = {'a': 1, 'b': 2, 'c': 3, 'd': 4}
    >>> d
    {'a': 1, 'c': 3, 'b': 2, 'd': 4}
    >>> d.keys()
    ['a', 'c', 'b', 'd']
    >>> d.values()
    [1, 3, 2, 4]
    >>> zip(d.values(),d.keys())
    [(1, 'a'), (3, 'c'), (2, 'b'), (4, 'd')]
    >>> dict(zip(d.values(),d.keys()))
    {1: 'a', 2: 'b', 3: 'c', 4: 'd'}

## source ##

- [Python 字典(Dictionary)](http://www.runoob.com/python/python-dictionary.html)