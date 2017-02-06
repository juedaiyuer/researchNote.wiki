#scikit-learn里面的支持向量机#

svm是一组监督学习方法用在分类，回归，孤立点检测  

它是机器学习中非常重要的监督学习模型  

svm优点

- 高维度空间的有效性
- 维度大于样本数仍然有效


    class sklearn.svm.SVC(C=1.0, kernel='rbf', degree=3, gamma='auto', coef0=0.0, shrinking=True, probability=False, tol=0.001, cache_size=200, class_weight=None, verbose=False, max_iter=-1, decision_function_shape=None, random_state=None)

>The implementation is based on libsvm. The fit time complexity is more than quadratic(二次的) with the number of samples which makes it hard to scale to dataset with more than a couple of 10000 samples.

##参数##

###C###

>float, optional (default=1.0),Penalty(惩罚) parameter C of the error term.  

###kernel###

>string, optional (default=’rbf’)  

>Specifies(指定) the kernel type to be used in the algorithm. It must be one of ‘linear’, ‘poly’, ‘rbf’, ‘sigmoid’, ‘precomputed’ or a callable. If none is given, ‘rbf’ will be used. If a callable is given it is used to pre-compute the kernel matrix from data matrices; that matrix should be an array of shape (n_samples, n_samples).

###degree###

>int, optional (default=3)

>Degree of the polynomial kernel function (‘poly’). Ignored by all other kernels.


SVM的起源是分类问题





##source##

- [Support Vector Machines-scikit Learn](http://scikit-learn.org/stable/modules/svm.html#svm)
- [sklearn.svm.SVC](http://scikit-learn.org/stable/modules/generated/sklearn.svm.SVC.html#sklearn.svm.SVC)
- [支持向量机通俗导论（理解SVM的三层境界)](http://blog.csdn.net/v_july_v/article/details/7624837)
- [手把手教你实现SVM算法（一）](http://blog.csdn.net/alvine008/article/details/9097105)
- [支持向量机通俗导论（理解SVM的三层境界）-36](http://www.36dsj.com/archives/24596)