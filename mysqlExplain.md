#mysql---explain查看执行计划#

**sakila数据库实验**

	mysql> explain select customer_id,first_name,last_name from customer\G;

	*************************** 1. row ***************************
		       id: 1
	  select_type: SIMPLE
		    table: customer
	   partitions: NULL
		     type: ALL
	possible_keys: NULL
		      key: NULL
		  key_len: NULL
		      ref: NULL
		     rows: 523
		 filtered: 100.00
		    Extra: NULL
	1 row in set, 1 warning (0.00 sec)

	ERROR: 
	No query specified


##说明##

- id:语句的执行顺序标识，如果在语句中没有子查询或联合,说明只有一个SELECT,于是这个列显示为1,否则内层的SELECT会顺序编号
- select_type:显示了对应的查询是简单还是复杂SELECT
- type:这是重要的列,显示连接使用了何种类型,从最好到最差的连接类型:const,eq_reg,ref,range,index,ALL
- possible_keys:显示可能应用在这张表中的索引.如果为空,没有可能的索引
- key:实际使用的索引.如果为NULL,则没有使用索引
- key_len:索引长度,在不损失精确性的情况下,长度越短越好
- ref:显示索引的哪一列被使用了,如果可能的话,是一个常数
- rows:MySQL认为必须检查的用来返回请求数据的行数
- extra:Using filesort(MySQL需要进行额外的步骤来发现如何对返回的行排序.它根据连接类型以及存储排序键值和匹配条件的全部行的行指针来排序全部行.查询需要优化)；Using tempory(MySQL需要建立临时表来存储查询结果,这通常发生在对不同列集进行ORDER BY上,而不是GROUP BY上)




