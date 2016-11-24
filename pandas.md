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

如果只传入一个字典，则结果Series中的索引就是原字典的键  

sdate中跟states索引相匹配，按照传入的states顺序进行排列

	>>> states=['California','Ohio','Oregon','Texas']
	>>> obj4=Series(sdata,index=states)
	>>> obj4
	California        NaN
	Ohio          35000.0
	Oregon        16000.0
	Texas         71000.0
	dtype: float64

pandas的isnull和notnull函数用于检查缺失数据

	>>> pd.isnull(obj4)
	California     True
	Ohio          False
	Oregon        False
	Texas         False
	dtype: bool

Series也有类似的实例方法

	>>> obj4.isnull()
	California     True
	Ohio          False
	Oregon        False
	Texas         False
	dtype: bool

Series最重要的功能是---算术运算中会自动对齐不同索引的数据；数据对齐功能

	>>> obj3+obj4
	California         NaN
	Ohio           70000.0
	Oregon         32000.0
	Texas         142000.0
	Utah               NaN
	dtype: float64

Series对象本身及其索引都有一个name属性

	>>> obj4.name='population'
	>>> obj4.index.name='state'
	>>> obj4
	state
	California        NaN
	Ohio          35000.0
	Oregon        16000.0
	Texas         71000.0
	Name: population, dtype: float64

Series的索引可以通过赋值的方式就地修改

	>>> obj.index=['Bob','Steve','Jeff','Ryan']
	>>> obj
	Bob      4
	Steve    7
	Jeff    -5
	Ryan     3
	dtype: int64


##DataFrame##

构建DataFrame，直接传入一个由等长列表或Numpy数组组成的字典  

自动加上索引，且全部列会被有序排列

	>>> data={'state':['Ohio','Ohio','Ohio','Nevada','Nevada'],'year':[2000,2001,2002,2001,2002],'pop':[1.5,1.7,3.6,2.4,2.9]}
	>>> frame=DataFrame(data)
	>>> frame
	   pop   state  year
	0  1.5    Ohio  2000
	1  1.7    Ohio  2001
	2  3.6    Ohio  2002
	3  2.4  Nevada  2001
	4  2.9  Nevada  2002


如果指定了列序列，则DataFrame的列就会按照指定顺序进行排列

	>>> DataFrame(data,columns=['year','state','pop'])
	   year   state  pop
	0  2000    Ohio  1.5
	1  2001    Ohio  1.7
	2  2002    Ohio  3.6
	3  2001  Nevada  2.4
	4  2002  Nevada  2.9

跟Series一样，如果传入的列在数据中找不到，就会产生NA值

	>>> frame2=DataFrame(data,columns=['year','state','pop','debt'],index=['one','two','three','four','five'])
	>>> frame2
		   year   state  pop debt
	one    2000    Ohio  1.5  NaN
	two    2001    Ohio  1.7  NaN
	three  2002    Ohio  3.6  NaN
	four   2001  Nevada  2.4  NaN
	five   2002  Nevada  2.9  NaN

	>>> frame2.columns
	Index([u'year', u'state', u'pop', u'debt'], dtype='object')


通过类似字典标记的方式或属性，可以将DataFrame的列获取为一个Series,拥有原DataFrame相同的索引，其name属性已经被相应地设置好

	>>> frame2['state']
	one        Ohio
	two        Ohio
	three      Ohio
	four     Nevada
	five     Nevada
	Name: state, dtype: object

	>>> frame2.year
	one      2000
	two      2001
	three    2002
	four     2001
	five     2002
	Name: year, dtype: int64

行也可以通过位置或名称的方式进行获取，比如用索引字段ix

	>>> frame2.ix['three']
	year     2002
	state    Ohio
	pop       3.6
	debt      NaN
	Name: three, dtype: object

列可以通过赋值的方式进行修改

	>>> frame2['debt']=16.5

	>>> frame2['debt']=np.arange(5.)
	>>> frame2
		   year   state  pop  debt
	one    2000    Ohio  1.5   0.0
	two    2001    Ohio  1.7   1.0
	three  2002    Ohio  3.6   2.0
	four   2001  Nevada  2.4   3.0
	five   2002  Nevada  2.9   4.0

将列表或数组赋值给某个列时，长度必须跟DataFrame的长度相匹配  

如果赋值的是一个Series，就会精确匹配DataFrame的索引，所有的空位都将被填上缺省值

	>>> val=Series([-1.2,-1.5,-1.7],index=['two','four','five'])
	>>> frame2['debt']=val
	>>> frame2
		   year   state  pop  debt
	one    2000    Ohio  1.5   NaN
	two    2001    Ohio  1.7  -1.2
	three  2002    Ohio  3.6   NaN
	four   2001  Nevada  2.4  -1.5
	five   2002  Nevada  2.9  -1.7

为不存在的列赋值会创建出一个新列

	>>> frame2['eastern']=frame2.state == 'Ohio'
	>>> frame2
		   year   state  pop  debt eastern
	one    2000    Ohio  1.5   NaN    True
	two    2001    Ohio  1.7  -1.2    True
	three  2002    Ohio  3.6   NaN    True
	four   2001  Nevada  2.4  -1.5   False
	five   2002  Nevada  2.9  -1.7   False

关键字del用于删除列

	>>> del frame2['eastern']
	>>> frame2
		   year   state  pop  debt
	one    2000    Ohio  1.5   NaN
	two    2001    Ohio  1.7  -1.2
	three  2002    Ohio  3.6   NaN
	four   2001  Nevada  2.4  -1.5
	five   2002  Nevada  2.9  -1.7


通过索引方式返回的列只是相应数据的视图而已，并不是副本。对返回的Series所做的任何就地修改全部会反映到源DataFrame上  

另一个常见的数据形式是嵌套字典（字典的字典）  

外层字典的键作为列，内层键则作为行索引

	>>> pop={'Nevada':{2001:2.4,2002:2.9},
	...     'Ohio':{2000:1.5,2001:1.7,2002:3.6}}
	>>> frame3=DataFrame(pop)
	>>> frame3
		  Nevada  Ohio
	2000     NaN   1.5
	2001     2.4   1.7
	2002     2.9   3.6

对结果进行转置

	>>> frame3.T
		    2000  2001  2002
	Nevada   NaN   2.4   2.9
	Ohio     1.5   1.7   3.6

内层字典的键会被合并，排序以形成最终的索引

	>>> DataFrame(pop,index=[2001,2002,2003])
		  Nevada  Ohio
	2001     2.4   1.7
	2002     2.9   3.6
	2003     NaN   NaN

设置DataFrame的index和columns的name属性

	>>> frame3.index.name='year';frame3.columns.name='state'
	>>> frame3
	state  Nevada  Ohio
	year
	2000      NaN   1.5
	2001      2.4   1.7
	2002      2.9   3.6

跟Series一样，values属性也会以二维ndarray的形式返回DataFrame中的数据

	>>> frame3.values
	array([[ nan,  1.5],
		   [ 2.4,  1.7],
		   [ 2.9,  3.6]])

如果DataFrame各列的数据类型不同，则值数组的数据类型就会选用兼容所有列的数据的数据类型

	>>> frame2.values
	array([[2000, 'Ohio', 1.5, nan],
		   [2001, 'Ohio', 1.7, -1.2],
		   [2002, 'Ohio', 3.6, nan],
		   [2001, 'Nevada', 2.4, -1.5],
		   [2002, 'Nevada', 2.9, -1.7]], dtype=object)



##索引对象##

pandas数据模型的重要组成部分  

负责管理轴标签和其它元数据。构建Series或DataFrame时，所用到的任何数组或其它序列的标签都会被转换成一个Index


	>>> obj=Series(range(3),index=['a','b','c'])
	>>> index=obj.index
	>>> index
	Index([u'a', u'b', u'c'], dtype='object')


Index对象是不可修改的(immutable),使index对象在多个数据结构之间安全共享  


##重新索引##

	>>> obj=Series([4.5,7.2,-5.3,3.6],index=['d','b','a','c'])
	>>> obj
	d    4.5
	b    7.2
	a   -5.3
	c    3.6
	dtype: float64

调用该Series的reindex将会根据新索引进行重排，索引值不存在引入缺失值

	>>> obj2=obj.reindex(['a','b','c','d','e'])
	>>> obj2
	a   -5.3
	b    7.2
	c    3.6
	d    4.5
	e    NaN
	dtype: float64

设定默认的缺失值

	>>> obj2=obj.reindex(['a','b','c','d','e'],fill_value=0)
	>>> obj2
	a   -5.3
	b    7.2
	c    3.6
	d    4.5
	e    0.0
	dtype: float64


对于时间序列这样的有序数据，重新索引时可以需要做一些插值处理  

method选项  

	>>> obj3=Series(['blue','purple','yellow'],index=[0,2,4])

reindex的插值method选项  

ffill或pad；前向填充或搬运值

	>>> obj3.reindex(range(6),method='ffill')
	0      blue
	1      blue
	2    purple
	3    purple
	4    yellow
	5    yellow
	dtype: object

对于DataFrame，reindex可以修改行索引，列，或两个都修改。如果仅传入一个序列，则会重新索引行

	>>> frame=DataFrame(np.arange(9).reshape((3,3)),index=['a','c','d'],columns=['Ohio','Texas','California'])
	>>> frame
	   Ohio  Texas  California
	a     0      1           2
	c     3      4           5
	d     6      7           8


	>>> frame2=frame.reindex(['a','b','c','d'])
	>>> frame2
	   Ohio  Texas  California
	a   0.0    1.0         2.0
	b   NaN    NaN         NaN
	c   3.0    4.0         5.0
	d   6.0    7.0         8.0


使用columns关键字即可重新索引列

	>>> states=['Texas','Utah','California']
	>>> frame.reindex(columns=states)
	   Texas  Utah  California
	a      1   NaN           2
	c      4   NaN           5
	d      7   NaN           8

可以同时对行和列进行重新索引，而插值则只能按行应用

	>>> frame.reindex(index=['a','b','c','d'],method='ffill',columns=states)
	   Texas  Utah  California
	a      1   NaN           2
	b      1   NaN           2
	c      4   NaN           5
	d      7   NaN           8


利用ix的标签索引功能，重新索引任务可以变得更简洁

	>>> frame.ix[['a','b','c','d'],states]
	   Texas  Utah  California
	a    1.0   NaN         2.0
	b    NaN   NaN         NaN
	c    4.0   NaN         5.0
	d    7.0   NaN         8.0


###reindex函数的参数###

	index		索引的新序列
	method		插值填充方式
	fill_value	在重新索引的过程中，需要引入缺失值时使用的替代值
	limit		前向或后向填充时的最大填充量
	level		在MultiIndex的指定级别上匹配简单索引，否则选取其子集
	copy		默认为true,无论如何都复制


##丢弃指定轴上的项##

	>>> obj=Series(np.arange(5.),index=['a','b','c','d','e'])
	>>> obj
	a    0.0
	b    1.0
	c    2.0
	d    3.0
	e    4.0
	dtype: float64

	>>> new_obj=obj.drop('c')
	>>> new_obj
	a    0.0
	b    1.0
	d    3.0
	e    4.0
	dtype: float64

对于DataFrame，可以删除任意轴上的索引值

	>>> data=DataFrame(np.arange(16).reshape((4,4)),index=['Ohio','Colorado','Utah','New York'],columns=['one','two','three','four'])
	>>> data
		      one  two  three  four
	Ohio        0    1      2     3
	Colorado    4    5      6     7
	Utah        8    9     10    11
	New York   12   13     14    15	


	>>> data.drop(['Colorado','Ohio'])
		      one  two  three  four
	Utah        8    9     10    11
	New York   12   13     14    15


	>>> data.drop('two',axis=1)
		      one  three  four
	Ohio        0      2     3
	Colorado    4      6     7
	Utah        8     10    11
	New York   12     14    15

	>>> data.drop(['two','four'],axis=1)
		      one  three
	Ohio        0      2
	Colorado    4      6
	Utah        8     10
	New York   12     14


##索引，选取和过滤##

类似于Numpy数组的索引，只不过Series的索引值不只是整数






##source##

- 利用python进行数据分析：第五章


