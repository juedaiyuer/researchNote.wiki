# apt-get命令 #

## 1. 简介 ##

>高级包装工具（英语：Advanced Packaging Tools,简称：APT）是Debian及其衍生发行版（如：ubuntu）的软件包管理器。APT可以自动下载，配置，安装二进制或者源代码格式的软件包，因此简化了Unix系统上管理软件的过程,apt-get命令一般需要root权限执行，所以一般跟着sudo命令

	#更新设置到最新系统
	apt-get update
	apt-get upgrade

## 2. 选项 ##

	-h		本帮助文件
	-q		输出到日志 - 无进展指示 
	-qq		不输出信息，错误除外 
	-d		仅下载 - 不安装或解压归档文件 
	-s		不实际安装。模拟执行命令
	-y		假定对所有的询问选是，不提示 
	-f		尝试修正系统依赖损坏处 
	-m		如果归档无法定位，尝试继续
	-u		同时显示更新软件包的列表 
	-b		获取源码包后编译 -V 显示详细的版本号
	-c=?	        阅读此配置文件
	-o=?	        设置自定的配置选项，如 -o dir::cache=/tmp

## 3. 常用实例 ##

	apt-cache search packagename				        搜索包
	apt-cache show packagename					获取包的相关信息，如说明、大小、版本等
	apt-get install packagename					安装包
	apt-get install packagename --reinstall 	                重新安装包
	apt-get -f install 					        修复安装”-f = –fix-missing”
	apt-get remove packagename 					删除包，保留配置文档
	apt-get remove packagename --purge 			        删除包，包括删除配置文件等
	apt-get update 						        更新源
	apt-get upgrade							更新已安装的包
	apt-get dist-upgrade						升级系统
	apt-get dselect-upgrade						使用dselect升级
	apt-cache depends packagename				        了解使用依赖
	apt-cache rdepends packagename				        是查看该包被哪些包依赖
	apt-get build-dep packagename				        安装相关的编译环境
	apt-get source packagename					下载该包的源代码
	apt-get clean							清理无用的包
	apt-get autoclean						清理无用的包
	apt-get check							检查是否有损坏的依赖

## 4. add-apt-repository ##

add-apt-repository是由python-software-properties这个工具包提供的，所以要先安装python-software-properties才能使用add-apt-repository

	apt-get install python-software-properties


### 5. PPA ###

PPA为Personal Package Archives个人软件包档案，Ubuntu Launchpad网站提供的一项服务，当然不仅限于Launchpad。相对于通过Deb包安装来说，使用PPA的好处是，一旦软件有更新，通过sudo apt-get upgrade这样命令就可以直接升级到新版本。

- [PPA](https://github.com/juedaiyuer/C_Research_note/wiki/ppa)

#### 5.1 搜索源 ####

- 搜索一些常用软件的PPA源
- [launchpad.net](https://launchpad.net/)

#### 5.2 添加 ####

	sudo apt-add-repository PPA源		添加到Source List中


### 5.3 界面GUI ###

- Ubuntu-Tweak 

### 5.4 source.list ####

	/etc/apt/source.list	位置
	sources.list.d文件		第三方软件的源








## source ##


