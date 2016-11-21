#pandas#

##引入约定##

	>>> from pandas import Series,DataFrame
	>>> import pandas as pd


##Series##

类似于一维数组的对象，由一组数据和相关的数据标签（索引）组成

	>>> obj=Series([4,7,-5,3])
	>>> obj
	0    4
	1    7
	2   -5
	3    3
	dtype: int64

通过values和index属性获取其数组表示形式和索引对象

	>>> obj.values
	array([ 4,  7, -5,  3])
	>>> obj.index
	RangeIndex(start=0, stop=4, step=1)

对各个数据点进行标记的索引

	>>> obj2=Series([4,7,-5,3],index=['d','b','a','c'])
	>>> obj2
	d    4
	b    7
	a   -5
	c    3
	dtype: int64

	>>> obj2.index
	Index([u'd', u'b', u'a', u'c'], dtype='object')


与普通Numpy数组相比，可以通过索引的方式选取Series中的单个或一组值

	>>> obj2['a']
	-5

	>>> obj2[['a','b','c']]
	a   -5
	b    7
	c    3
	dtype: int64

将Series看成一个定长的有序字典

	>>> 'b' in obj2
	True
	>>> 'e' in obj2
	False

如果数据被存放在一个python字典中，可以直接通过这个字典创建Series

	>>> sdata={'Ohio':35000,'Texas':71000,'Oregon':16000,'Utah':5000}
	>>> obj3=Series(sdata)
	>>> obj3
	Ohio      35000
	Oregon    16000
	Texas     71000
	Utah       500


##source##

- 利用python进行数据分析：第五章


