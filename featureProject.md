#sklearn特征工程#

****

##数据预处理##

**sklearn.preproccessing**

| 类 |功能|说明|
|--------|--------|--------|
|StandardScaler|无量纲化|标准化，基于特征矩阵的列，将特征值转换至服从标准正态分布|
|MinMaxScaler|无量纲化|区间缩放，基于最大最小值，将特征值转换到[0, 1]区间上|
|Normalizer|归一化|基于特征矩阵的行，将样本向量转换为“单位向量”|
|Binarizer|二值化|基于给定阈值，将定量特征按阈值划分|
|OneHotEncoder|哑编码|将定性数据编码为定量数据|
|Imputer|缺失值计算|计算缺失值，缺失值可填充为均值等|
|PolynomialFeatures|多项式数据转换|多项式数据转换|
|FunctionTransformer|自定义单元数据转换|使用单变元的函数来转换数据|

---

###无量纲化###

无量纲化使不同规格的数据转换到同一规格。常见的无量纲化方法有标准化和区间缩放法。标准化的前提是特征值服从正态分布，标准化后，其转换成标准正态分布。区间缩放法利用了边界值信息，将特征的取值区间缩放到某个特点的范围，例如[0, 1]等。  

标准化需要计算特征的均值和标准差，公式表达为：

![ml/927391-20160502113957732-1062097580.png](https://github.com/juedaiyuer/my_images/blob/master/ml/927391-20160502113957732-1062097580.png)

使用preproccessing库的StandardScaler类对数据进行标准化的代码如下：  

    from sklearn.preprocessing import StandardScaler

    #标准化，返回值为标准化后的数据
    StandardScaler().fit_transform(iris.data)

**文档位置**

Page:1836  

---

###区间缩放法###

区间缩放法的思路有多种，常见的一种为利用两个最值进行缩放，公式表达为：

![ml/927391-20160502113301013-1555489078.png](https://github.com/juedaiyuer/my_images/blob/master/ml/927391-20160502113301013-1555489078.png)

使用preproccessing库的MinMaxScaler类对数据进行区间缩放的代码如下：

    from sklearn.preprocessing import MinMaxScaler

    #区间缩放，返回值为缩放到[0, 1]区间的数据
    MinMaxScaler().fit_transform(iris.data)


###标准化与归一化的区别###

使用preproccessing库的Normalizer类对数据进行归一化的代码如下：

    from sklearn.preprocessing import Normalizer

    #归一化，返回值为归一化后的数据
    Normalizer().fit_transform(iris.data)

###对定量特征二值化###

定量特征二值化的核心在于设定一个阈值，大于阈值的赋值为1，小于等于阈值的赋值为0，公式表达如下：

![ml/927391-20160502115121216-456946808.png](https://github.com/juedaiyuer/my_images/blob/master/ml/927391-20160502115121216-456946808.png)

使用preproccessing库的Binarizer类对数据进行二值化  

###对定性特征哑编码###

由于IRIS数据集的特征皆为定量特征，故使用其目标值进行哑编码（实际上是不需要的）。使用preproccessing库的OneHotEncoder类对数据进行哑编码

###缺失值计算###

使用preproccessing库的Imputer类对数据进行缺失值计算  

###数据变换###

常见的数据变换有基于多项式的、基于指数函数的、基于对数函数的  

使用preproccessing库的PolynomialFeatures类对数据进行多项式转换  

基于单变元函数的数据变换可以使用一个统一的方式完成，使用preproccessing库FunctionTransformer对数据进行对数函数转换  

****


##特征过滤##

>Filter methods  不需要结合特定的算法，简单快速，常用于预处理


##知乎摘抄##

特征选择主要分为两大类：

- 特征过滤
- 包装选择

特征选择：主要通过卡方检验，相关系数判定等方式  

特征选择过程中，可以求出每个特征与 Label 的相关系数，然后排序进行选择。常见的相关系数有： Pearson皮尔森相关系数（积矩相关系数）和Spearman相关系数（秩相关系数）  

**区别**

- Pearson相关系数只能捕获线性关系
- Spearman 可以捕获单调线性关系（包括非线性关系）取值范围是[-1,1]

包装选择：主要有Lasso回归进行特征选择，或者使用基于决策树的特征选择，比如随机森林，GBDT  

作者：codlife
链接：https://www.zhihu.com/question/28641663/answer/146730530
来源：知乎
著作权归作者所有，转载请联系作者获得授权。

****



##source##

- [使用sklearn做单机特征工程](http://www.cnblogs.com/jasonfreak/p/5448385.html)
- [机器学习中，有哪些特征选择的工程方法？-知乎](https://www.zhihu.com/question/28641663?sort=created)
- [特征选择简明指南](https://zhuanlan.zhihu.com/p/24720951)
- scikit-learn-docs（个人笔记版）.pdf（Page:1808）