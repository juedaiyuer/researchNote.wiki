#PPA#

起因：在安装wine的时候，用到了这个科技名词，于是日记就此开展

>软件安装方法-PPA源安装方式  

>PPA 全称为 Personal Package Archives（个人软件包档案），是 Ubuntu Launchpad 网站提供的一项服务，当然不仅限于 Launchpad 。它允许个人用户上传软件源代码，通过 Launchpad 进行编译并发布为二进制软件包，作为 apt/新立得源供其他用户下载和更新。在Launchpad网站上的每一个用户和团队都可以拥有一个或多个PPA  

>通常 PPA 源里的软件是官方源里没有的，或者是最新版本的软件。相对于通过 Deb 包安装来说，使用 PPA 的好处是，一旦软件有更新，通过 sudo apt-get upgrade 这样命令就可以直接升级到新版本  

##搜索一些常用软件的PPA源##

	检索[launchpad.net](https://launchpad.net/)

	#PPA源添加到source list
	sudo apt-add-repository ppa:user/ppa-name

	sudo apt-get update

	sudo apt-get install 软件名

	#删除
	rm对应文件
	/etc/apt/sources.list.d


- ubuntu提供了GUI界面的第三方源管理工具







