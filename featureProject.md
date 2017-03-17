# sklearn特征工程 #

****

## 2 数据预处理 ##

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

### 无量纲化 ###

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

### 区间缩放法 ###

区间缩放法的思路有多种，常见的一种为利用两个最值进行缩放，公式表达为：

![ml/927391-20160502113301013-1555489078.png](https://github.com/juedaiyuer/my_images/blob/master/ml/927391-20160502113301013-1555489078.png)

使用preproccessing库的MinMaxScaler类对数据进行区间缩放的代码如下：

    from sklearn.preprocessing import MinMaxScaler

    #区间缩放，返回值为缩放到[0, 1]区间的数据
    MinMaxScaler().fit_transform(iris.data)


### 标准化与归一化的区别 ###

使用preproccessing库的Normalizer类对数据进行归一化的代码如下：

    from sklearn.preprocessing import Normalizer

    #归一化，返回值为归一化后的数据
    Normalizer().fit_transform(iris.data)

### 对定量特征二值化 ###

定量特征二值化的核心在于设定一个阈值，大于阈值的赋值为1，小于等于阈值的赋值为0，公式表达如下：

![ml/927391-20160502115121216-456946808.png](https://github.com/juedaiyuer/my_images/blob/master/ml/927391-20160502115121216-456946808.png)

使用preproccessing库的Binarizer类对数据进行二值化  

### 对定性特征哑编码 ###

由于IRIS数据集的特征皆为定量特征，故使用其目标值进行哑编码（实际上是不需要的）。使用preproccessing库的OneHotEncoder类对数据进行哑编码

### 缺失值计算 ###

使用preproccessing库的Imputer类对数据进行缺失值计算  

### 数据变换 ###

常见的数据变换有基于多项式的、基于指数函数的、基于对数函数的  

使用preproccessing库的PolynomialFeatures类对数据进行多项式转换  

基于单变元函数的数据变换可以使用一个统一的方式完成，使用preproccessing库FunctionTransformer对数据进行对数函数转换  

****

## 3 特征选择 ##

| 类| 所属方式 |说明|
|--------|--------|--------|
|VarianceThreshold|Filter|方差选择法|
|SelectKBest|Filter|可选关联系数、卡方校验、最大信息系数作为得分计算的方法|
|RFE|Wrapper|递归地训练基模型，将权值系数较小的特征从特征集合中消除|
|SelectFromModel|Embedded|训练基模型，选择权值系数较高的特征|

**sklearn.feature_selection**

当数据预处理完成后，我们需要选择有意义的特征输入机器学习的算法和模型进行训练。通常来说，从两个方面考虑来选择特征：

- 特征是否发散：如果一个特征不发散，例如方差接近于0，也就是说样本在这个特征上基本上没有差异，这个特征对于样本的区分并没有什么用
- 特征与目标的相关性：这点比较显见，与目标相关性高的特征，应当优选选择。除方差法外，本文介绍的其他方法均从相关性考虑

根据特征选择的形式又可以将特征选择方法分为3种：

- Filter：过滤法，按照发散性或者相关性对各个特征进行评分，设定阈值或者待选择阈值的个数，选择特征
- Wrapper：包装法，根据目标函数（通常是预测效果评分），每次选择若干特征，或者排除若干特征
- Embedded：嵌入法，先使用某些机器学习的算法和模型进行训练，得到各个特征的权值系数，根据系数从大到小选择特征。类似于Filter方法，但是是通过训练来确定特征的优劣

- [sklearnFeatureSelection](https://github.com/juedaiyuer/researchNote/wiki/sklearnFeatureSelection)个人wiki版本

### 3.1 Filter ###

#### 3.1.1 方差选择法 ####

使用方差选择法，先要计算各个特征的方差，然后根据阈值，选择方差大于阈值的特征。使用feature_selection库的VarianceThreshold类来选择特征  



#### 3.1.2 相关系数法 ####

使用相关系数法，先要计算各个特征对目标值的相关系数以及相关系数的P值。用feature_selection库的SelectKBest类结合相关系数来选择特征

    from sklearn.feature_selection import SelectKBest
    from scipy.stats import pearsonr

    #选择K个最好的特征，返回选择特征后的数据
    #第一个参数为计算评估特征是否好的函数，该函数输入特征矩阵和目标向量，输出二元组（评分，P值）的数组，数组第i项为第i个特征的评分和P值。在此定义为计算相关系数
    #参数k为选择的特征个数
    SelectKBest(lambda X, Y: array(map(lambda x:pearsonr(x, Y), X.T)).T, k=2).fit_transform(iris.data, iris.target)

#### 3.1.3 卡方检验 ####

基于单变量假设检验的特征选择，是检测两变量是否相关的常用手段，，那么就可以很自然的利用chi-square值来做降维，保留相关程度大的变量  

>Univariate feature selection works by selecting the best features based on univariate statistical tests. It can be seen as a preprocessing step to an estimator. 

- [卡方检验](http://wiki.mbalib.com/wiki/%E5%8D%A1%E6%96%B9%E6%A3%80%E9%AA%8C)
- [卡方检验原理及应用](https://segmentfault.com/a/1190000003719712)

经典的卡方检验是检验定性自变量对定性因变量的相关性。假设自变量有N种取值，因变量有M种取值，考虑自变量等于i且因变量等于j的样本频数的观察值与期望的差距，构建统计量：

![ml/ChiSquareTest.png](https://github.com/juedaiyuer/my_images/blob/master/ml/ChiSquareTest.png)

　这个统计量的含义简而言之就是自变量对因变量的相关性。用feature_selection库的SelectKBest类结合卡方检验来选择特征的代码如下：

    from sklearn.feature_selection import SelectKBest
    from sklearn.feature_selection import chi2

    #选择K个最好的特征，返回选择特征后的数据
    SelectKBest(chi2, k=2).fit_transform(iris.data, iris.target)

#### 3.1.4 互信息法 ####

经典的互信息也是评价定性自变量对定性因变量的相关性的，互信息计算公式如下：

![ml/mic.png](https://github.com/juedaiyuer/my_images/blob/master/ml/mic.png)

### 3.2 Wrapper ###

包装筛选往往利用一些在训练过程中可以计算各个特征对应权重的算法来达到选择特征的目的。在sklearn中有一个专门的模块 SelectFromModel 来帮助我们实现这个过程。

#### 3.2.1 递归特征消除法 ####

递归消除特征法使用一个基模型来进行多轮训练，每轮训练后，消除若干权值系数的特征，再基于新的特征集进行下一轮训练。使用feature_selection库的RFE类来选择特征的代码如下：

    from sklearn.feature_selection import RFE
    from sklearn.linear_model import LogisticRegression

    #递归特征消除法，返回特征选择后的数据
    #参数estimator为基模型
    #参数n_features_to_select为选择的特征个数
    RFE(estimator=LogisticRegression(), n_features_to_select=2).fit_transform(iris.data, iris.target)

### 3.3 Embedded ###

#### 3.3.1 基于惩罚项的特征选择法 ####

使用带惩罚项的基模型，除了筛选出特征外，同时也进行了降维。使用feature_selection库的SelectFromModel类结合带L1惩罚项的逻辑回归模型，来选择特征的代码如下：

    from sklearn.feature_selection import SelectFromModel
    from sklearn.linear_model import LogisticRegression

    #带L1惩罚项的逻辑回归作为基模型的特征选择
    SelectFromModel(LogisticRegression(penalty="l1", C=0.1)).fit_transform(iris.data, iris.target)

#### 3.3.2 基于树模型的特征选择法 ####

树模型中GBDT也可用来作为基模型进行特征选择，使用feature_selection库的SelectFromModel类结合GBDT模型，来选择特征的代码如下：

    from sklearn.feature_selection import SelectFromModel
    from sklearn.ensemble import GradientBoostingClassifier

    #GBDT作为基模型的特征选择
    SelectFromModel(GradientBoostingClassifier()).fit_transform(iris.data, iris.target)

## 4 降维 ##

当特征选择完成后，可以直接训练模型了，但是可能由于特征矩阵过大，导致计算量大，训练时间长的问题，因此降低特征矩阵维度也是必不可少的。常见的降维方法除了以上提到的基于L1惩罚项的模型以外，另外还有主成分分析法（PCA）和线性判别分析（LDA），线性判别分析本身也是一个分类模型。PCA和LDA有很多的相似点，其本质是要将原始的样本映射到维度更低的样本空间中，但是PCA和LDA的映射目标不一样：PCA是为了让映射后的样本具有最大的发散性；而LDA是为了让映射后的样本有最好的分类性能。所以说PCA是一种无监督的降维方法，而LDA是一种有监督的降维方法。  

| 类| 所属方式 |说明|
|--------|--------|--------|
|decomposition|PCA|主成分分析法|
|lda|LDA|线性判别分析法|

[机器学习中的数学(4)-线性判别分析（LDA）, 主成分分析(PCA)](http://www.cnblogs.com/LeftNotEasy/archive/2011/01/08/lda-and-pca-machine-learning.html)

### 4.1 主成分分析法（PCA） ###

使用decomposition库的PCA类选择特征的代码如下：

    from sklearn.decomposition import PCA

    #主成分分析法，返回降维后的数据
    #参数n_components为主成分数目
    PCA(n_components=2).fit_transform(iris.data)

### 4.2 线性判别分析法（LDA） ###

使用lda库的LDA类选择特征的代码如下：

    from sklearn.lda import LDA

    #线性判别分析法，返回降维后的数据
    #参数n_components为降维后的维数
    LDA(n_components=2).fit_transform(iris.data, iris.target)




****

## 特征过滤 ##

>Filter methods  不需要结合特定的算法，简单快速，常用于预处理


## 知乎摘抄 ##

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



## source ##

- [使用sklearn做单机特征工程](http://www.cnblogs.com/jasonfreak/p/5448385.html)
- [机器学习中，有哪些特征选择的工程方法？-知乎](https://www.zhihu.com/question/28641663?sort=created)
- [特征工程到底是什么？-知乎](https://www.zhihu.com/question/29316149)
- [特征选择简明指南](https://zhuanlan.zhihu.com/p/24720951)
- [机器学习中的数学(4)-线性判别分析（LDA）, 主成分分析(PCA)](http://www.cnblogs.com/LeftNotEasy/archive/2011/01/08/lda-and-pca-machine-learning.html)
- [1.13. Feature selection-scikit learn官方文档](http://scikit-learn.org/stable/modules/feature_selection.html#univariate-feature-selection)
- scikit-learn-docs（个人笔记版）.pdf（Page:1808）