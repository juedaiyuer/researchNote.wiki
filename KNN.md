#K-近邻#

KNN.py文件

需要导入的模块
	
	from numpy import *
	import operator

---

改变当前路径到存储KNN.py文件的位置,当前python下有效

	import sys
	sys.path.append("file/loc")
	import 模块

导入kNN.py文件
	
	>>> import kNN

kNN模块定义了函数createDataSet，创建变量group和labels  

group有4组数据，每组数据有两个已知的属性或者特征值  

label每个数据点的标签信息，包含的元素个数等于group矩阵行数  

	>>> group,labels=kNN.createDataSet()
	>>> group
	array([[ 1. ,  1.1],
		   [ 1. ,  1. ],
		   [ 0. ,  0. ],
		   [ 0. ,  0.1]])
	>>> labels
	['A', 'A', 'B', 'B']


##文本文件中解析数据##


	'''
		输入向量inX 用于分类
		输入的训练样本集dataSet
		标签向量labels
		k 选择最近邻居的数目

		标签向量的元素数目和矩阵dataSet的行数相同

	'''

	def classify0(inX, dataSet, labels, k):
		
		#距离计算
		#数学公式：计算空间上两点的距离
		dataSetSize = dataSet.shape[0]
		diffMat = tile(inX, (dataSetSize,1)) - dataSet
		sqDiffMat = diffMat**2
		sqDistances = sqDiffMat.sum(axis=1)
		distances = sqDistances**0.5
		
		#计算完所有点的距离，数据排序
		#classCount字典
		sortedDistIndicies = distances.argsort()     
		classCount={}          
		for i in range(k):
		    voteIlabel = labels[sortedDistIndicies[i]]
		    classCount[voteIlabel] = classCount.get(voteIlabel,0) + 1
		sortedClassCount = sorted(classCount.iteritems(), key=operator.itemgetter(1), reverse=True)
		return sortedClassCount[0][0]

为了预测数据所在的分类

	>>> kNN.classify0([0,0],group,labels,3)
	'B'

构造了一个分类器  

测试分类器的效果，使用已知答案的数据，检验分类器给出的结果是否符合预期结果，错误率是常用的评估方法


##改进约会网站配对效果##

###准备数据###

从文本文件中解析数据
	


##命令行下的调试##

	>>> from numpy import *
	>>> import operator
	>>> from os import listdir
	>>> def createDataSet():
	...     group = array([[1.0,1.1],[1.0,1.0],[0,0],[0,0.1]])
	...     labels = ['A','A','B','B']
	...     return group, labels
	... 
	>>> createDataSet()
	(array([[ 1. ,  1.1],
		   [ 1. ,  1. ],
		   [ 0. ,  0. ],
		   [ 0. ,  0.1]]), ['A', 'A', 'B', 'B'])
	>>> dataSet=createDataSet()
	>>> dataSet
	(array([[ 1. ,  1.1],
		   [ 1. ,  1. ],
		   [ 0. ,  0. ],
		   [ 0. ,  0.1]]), ['A', 'A', 'B', 'B'])


##source##

- 机器学习实战：第2章 k-近邻算法












