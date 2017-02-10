#svm笔记#

>按照自己的学习步骤和进度进行的SVM学习笔记

##了解SVM##

支持向量机，因其英文名为support vector machine，故一般简称SVM，通俗来讲，它是一种二类分类模型，其基本模型定义为特征空间上的间隔最大的线性分类器，其学习策略便是间隔最大化，最终可转化为一个凸二次规划问题的求解。

>二类分类模型  

###分类标准的起源：logistic回归###

>logistic函数，又称为sigmoid函数  

<div align=center><img alt="logistic.png" src="https://github.com/juedaiyuer/my_images/blob/master/ml/svm/logistic.png"/></div>

###线性分类的一个例子###

>如何确定这个超平面，从直观上而言，这个超平面应该是最适合分开两类数据的直线。而判定“最适合”的标准就是这条直线离直线两边的数据的间隔最大。所以，得寻找有着最大间隔的超平面。  


###函数间隔Functional margin与几何间隔Geometrical margin###

>几何间隔就是函数间隔除||w||


###最大间隔分类器Maximum Margin Classifier的定义###

**对一个数据点进行分类，当超平面离数据点的“间隔”越大，分类的确信度（confidence）也越大。**所以，为了使得分类的确信度尽量高，需要让所选择的超平面能够最大化这个“间隔”值。这个间隔就是下图中的Gap的一半。

<div align=center><img alt="logistic.png" src="https://github.com/juedaiyuer/my_images/blob/master/ml/svm/maximumMarginClassifier.jpeg"/></div>


##深入SVM##




##source##

- [支持向量机通俗导论（理解SVM的三层境界）](http://blog.csdn.net/v_july_v/article/details/7624837)-为知笔记-已归档


##book##

- 