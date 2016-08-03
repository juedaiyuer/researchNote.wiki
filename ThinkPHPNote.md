#ThinkPHP笔记#

>版本:3.2.2  

##单一入口框架##

在一个网站中,所有的请求都是指向一个脚本文件


##创建一个项目##

	#应用目录Application要可写


##运行流程##

1. 加载thinkphp.php,代码为:require './ThinkPHP/ThinkPHP.php';
2. 加载核心文件 
3. 加载项目的文件,分析URL,调用相关控制器

	index.php?m=index&a=index


##配置文件##

	#convention.php
	#惯例配置文件
	



##source##

- ThinkPHP3.2.2.pdf

