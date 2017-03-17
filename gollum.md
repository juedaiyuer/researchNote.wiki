#个人wiki---gollum#

基于Git的wiki管理:gollum  

[gollum](https://github.com/gollum/gollum)  

gollum 是github的使用的一个基于markdown的 wiki系统的构造工具，简单实用。gollum直接和git集成不需要数据库，你可以选择在Web页面撰写文档，也可以用你喜欢的markdown工具编辑文档在命令行进行提交。 “markdown+git = wiki” 这对程序员来讲绝对是最优(zhe)雅(teng)的方式  

##gem安装方法##

[官网安装方法](https://github.com/gollum/gollum/wiki/Installation)

	#Ubuntu 14.04安装方法
	$ sudo apt-get update
	$ sudo apt-get install ruby1.9.1 ruby1.9.1-dev make zlib1g-dev libicu-dev build-essential git
	$ sudo gem install gollum
	
	#检查安装是否成功
	$ gollum -v


##使用##

	#进入文件
	$ git init 
	$ gollum

	# 启动之后，报出相关的运行信息
    [2017-03-17 10:37:08] INFO  WEBrick::HTTPServer#start: pid=4457 port=4567

	#浏览器访问
	http://localhost:4567/


##source##

- [gollum:给wiki插上git的翅膀](http://www.jianshu.com/p/9c35812b9bae)
