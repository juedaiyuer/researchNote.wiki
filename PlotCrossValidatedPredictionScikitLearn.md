#Plotting Cross-Validated Prediction#

Validated 验证  

This example shows how to use cross_val_predict to visualize prediction errors.  

可视化预测偏差

##cross validation##

- 原始数据一部分为train data,另一部分为test data 
- test data上测试的结果叫做validation error
- 多次随机划分train data和test data,分别算出各自的validation error,得到的一组validation error可以较好的准确衡量算法的好坏
- cross validation是在数据量有限额情况下非常好的一个evaluate performance的方法
- 划分train data和test data的方法有很多种


###主要函数###
	
	#cross_val_score函数返回值就是对于每次不同的的划分raw data时，在test data上得到的分类的准确率	
	#clf	分类器
	#cv		代表不同的cross validation的方法
	#		int数字	提供raw target参数		代表使用StratifiedKFold分类方式
	#				没有提供raw target参数	代表使用KFold分类方式
	scores = cross_validation.cross_val_score(clf, raw data, raw target, cv=5, score_func=None)




##cross_val_predict##



##代码##

	#sklearn自带了一些数据集
	from sklearn import datasets
	from sklearn.model_selection import cross_val_predict
	from sklearn import linear_model
	import matplotlib.pyplot as plt

	lr = linear_model.LinearRegression()
	boston = datasets.load_boston()
	y = boston.target

	# cross_val_predict returns an array of the same size as `y` where each entry
	# is a prediction obtained by cross validation:
	predicted = cross_val_predict(lr, boston.data, y, cv=10)

	fig, ax = plt.subplots()
	ax.scatter(y, predicted)
	ax.plot([y.min(), y.max()], [y.min(), y.max()], 'k--', lw=4)
	ax.set_xlabel('Measured')
	ax.set_ylabel('Predicted')
	plt.show()
