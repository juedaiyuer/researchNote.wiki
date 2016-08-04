#ThinkPHP3.2.3的变量#

##I方法##

	I('变量类型.变量名/修饰符',['默认值'],['过滤方法'],['额外数据源'])

	// 采用过滤
	// 采用htmlspecialchars方法对$_GET['name'] 进行过滤,如果不存在则返回空字符串
	echo I('get.name','','htmlspecialchars');

	// 获取整个$_GET 数组
	I('get.');

	//获取PATHINFO方式的URL参数
	I('path.1')
	I('path.2')
	I('path.n')


##变量过滤##

	//默认的过滤机制,DEFAULT_FILTER

	
	
