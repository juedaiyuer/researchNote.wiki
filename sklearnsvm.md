#scikit-learn里面的支持向量机#

svm是一组监督学习方法用在分类，回归，孤立点检测  

它是机器学习中非常重要的监督学习模型  

svm优点

- 高维度空间的有效性
- 维度大于样本数仍然有效


    class sklearn.svm.SVC(C=1.0, kernel='rbf', degree=3, gamma='auto', coef0=0.0, shrinking=True, probability=False, tol=0.001, cache_size=200, class_weight=None, verbose=False, max_iter=-1, decision_function_shape=None, random_state=None)

>The implementation is based on libsvm. The fit time complexity is more than quadratic(二次的) with the number of samples which makes it hard to scale to dataset with more than a couple of 10000 samples.

##参数##

- [sklearn.svm.SVC](http://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC)

###C###

>float, optional (default=1.0),Penalty(惩罚) parameter C of the error term.  

###kernel###

>string, optional (default=’rbf’)  

>Specifies(指定) the kernel type to be used in the algorithm. It must be one of ‘linear’, ‘poly’, ‘rbf’, ‘sigmoid’, ‘precomputed’ or a callable. If none is given, ‘rbf’ will be used. If a callable is given it is used to pre-compute the kernel matrix from data matrices; that matrix should be an array of shape (n_samples, n_samples).

###degree###

>int, optional (default=3)

>Degree of the polynomial kernel function (‘poly’). Ignored by all other kernels.


###gamma###

>float, optional (default=’auto’)  

>Kernel coefficient for ‘rbf’, ‘poly’ and ‘sigmoid’. If gamma is ‘auto’ then 1/n_features will be used instead.  

###coef0###

>float, optional (default=0.0)  

>Independent term in kernel function. It is only significant in ‘poly’ and ‘sigmoid’.


###probability###

>boolean, optional (default=False)  

>Whether to enable probability estimates(概率估计). This must be enabled prior to calling fit, and will slow down that method.

###shrinking###

>boolean, optional (default=True)  

>Whether to use the shrinking heuristic.

###tol###

>float, optional (default=1e-3)  

>Tolerance for stopping criterion.

###cache_size###

>float, optional  

>Specify the size of the kernel cache (in MB).

###class_weight###

>{dict, ‘balanced’}, optional   

>Set the parameter C of class i to class_weight[i]*C for SVC. If not given, all classes are supposed to have weight one. The “balanced” mode uses the values of y to automatically adjust weights inversely proportional to class frequencies in the input data as n_samples / (n_classes * np.bincount(y))

###verbose###

>bool, default: False  

>Enable verbose output. Note that this setting takes advantage of a per-process runtime setting in libsvm that, if enabled, may not work properly in a multithreaded context.

###max_iter###

>int, optional (default=-1)  

>Hard limit on iterations within solver, or -1 for no limit.

###decision_function_shape###

>‘ovo’, ‘ovr’ or None, default=None  

>Whether to return a one-vs-rest (‘ovr’) decision function of shape (n_samples, n_classes) as all other classifiers, or the original one-vs-one (‘ovo’) decision function of libsvm which has shape (n_samples, n_classes * (n_classes - 1) / 2). The default of None will currently behave as ‘ovo’ for backward compatibility and raise a deprecation warning, but will change ‘ovr’ in 0.19.  

>New in version 0.17: decision_function_shape=’ovr’ is recommended.  

>Changed in version 0.17: Deprecated decision_function_shape=’ovo’ and None.  

###random_state###

>int seed, RandomState instance, or None (default)  

>The seed of the pseudo random number generator to use when shuffling the data for probability estimation.


##分类##

SVC（C-Support Vector Classification）：支持向量分类，基于libsvm实现的，数据拟合的时间复杂度是数据样本的二次方，这使得他很难扩展到10000个数据集，当输入是多类别时（SVM最初是处理二分类问题的），通过一对一的方案解决，当然也有别的解决办法.  

###SVM解决多分类问题的方法###

>SVM算法最初是为二值分类问题设计的，当处理多类问题时，就需要构造合适的多类分类器  


####直接法####

直接在目标函数上进行修改，将多个分类面的参数求解合并到一个最优化问题中，通过求解该最优化问题“一次性”实现多类分类。这种方法看似简单，但其计算复杂度比较高，实现起来比较困难，只适合用于小型问题  


####间接法####



##source##

- [Support Vector Machines-scikit Learn-官方文档](http://scikit-learn.org/stable/modules/svm.html#svm)
- [sklearn.svm.SVC-官方文档](http://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC)
- [支持向量机通俗导论（理解SVM的三层境界)](http://blog.csdn.net/v_july_v/article/details/7624837)
- [手把手教你实现SVM算法（一）](http://blog.csdn.net/alvine008/article/details/9097105)
- [支持向量机通俗导论（理解SVM的三层境界）-36](http://www.36dsj.com/archives/24596)
- [SVM实现多分类的三种方案](http://www.cnblogs.com/CheeseZH/p/5265959.html)