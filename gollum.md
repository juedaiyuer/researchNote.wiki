#个人wiki---gollum#

基于Git的wiki管理:gollum  

[gollum](https://github.com/gollum/gollum)  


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

	#浏览器访问
	http://localhost:4567/



