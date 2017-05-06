# git个人笔记 #

## 1. 命令 ##

	git rm			删除
	git add . 		一次性添加未提交的文件


### 1.1 命令流程图 ###

![git.png](https://github.com/juedaiyuer/my_images/blob/master/git/git.png)


### 1.2 如何查看远程库与本地库之间的改动 ###

远程主机的版本库有了更新(git术语为commit),需要将这些更新取回本地  

	git fetch <远程主机名> <分支名>		获取远程库最新信息
	git diff 本地库 远程库 				查看改动
	git pull 							直接拉取远程库并且合并；实际上git fetch,git merge更安全些,可以在git fetch之后,查看更改情况.
	git branch -r						远程主机名/分支名
	git branch -a 						查看所有分支
	git checkout -b newBranch 			远程主机名/分支名 在分支的基础上创建一个新的分支
	git merge 							远程主机名/分支名 在本地分支上合并远程分支 
	git rebase 远程主机名/分支名 
 

>git pull 本质是将远程库拉到了本地库(不包括工作区,暂存区...)


	#首次使用git,需要设定本地库的用户邮箱和用户名
	git config --global user.email "you@example.com"
	git config --global user.name "Your Name"

	git remote -v																	show what urls you have set
	git remote set-url origin https://github.com/YOUR-USERNAME/your-repo.git		set your url



## push需要每次输入用户名和密码 ##

	#一般在用https的时候,每一次push,都需要输入用户名和密码,所有用到了cache技巧来避免；
	#个人习惯设置1天的时间，单位秒
	git config --global credential.helper cache
	git config --global credential.helper 'cache --timeout=86400'


## 使用命令查看git的配置文件 ##

	git config --local -e

	--local 查看仓库级的config


## git checkout ##

创建分支和切换分支  

	git branch name		创建新分支
	git checkout name	切换到新分支
	git checkout -b name	前两个命令的总和

	git brach 不带参数：列出本地已经存在的分支，并且在当前分支的前面加“*”号标记

### HEAD是checkout的灵魂 ###

## Ubuntu升级git版本 ##

    $ sudo add-apt-repository ppa:git-core/ppa
    $ sudo apt-get update
    $ sudo apt-get install git


---


## 自己使用的.gitignore ##

### 配置语法 ###

- 以斜杠“/”开头表示目录；
- 以星号“*”通配多个字符；
- 以问号“?”通配单个字符
- 以方括号“[]”包含单个字符的匹配列表；
- 以叹号“!”表示不忽略(跟踪)匹配到的文件或目录；


### 示例 ###

	fd1/*	忽略目录fd1下的全部内容，包括子目录


### 文件内容 ###

	#忽略~结尾的文件
	*~

	
## git安装 ##

雪峰大大博客上已经详细讲述...

[廖雪峰](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)


---

## 图形化客户端 ##

>方便每次的push操作

- SmartGit（跨平台）-using，需要付费
- SourceTree(跨平台)
- git gui---using


### Git Gui ###

	sudo apt-get install git-gui

Alt+F2，输入git gui来运行






* * *

### SmartGit ###

- [SmartGit](http://www.syntevo.com/smartgit/)

付费软件  
目前运行进入文件目录，运行bin下的sh文件，个人习惯  

**授权文件**

    Windows： %APPDATA%\syntevo\SmartGit\
    OS X：    ~/Library/Preferences/SmartGit/
    Unix/Linux：  ~/.smartgit/

and remove the file settings.xml


**命令行下载**

    sudo add-apt-repository ppa:eugenesan/ppa
    sudo apt-get update
    sudo apt-get install smartgithg


* * *




## source ##

- [git checkout 命令详解](http://www.tuicool.com/articles/A3Mn6f)
- [10个迅速提升你Git水平的提示](https://www.oschina.net/translate/10-tips-git-next-level)
- [git有哪些好用的图形化客户端？目前用的最多的是？---知乎](https://www.zhihu.com/question/22932048?sort=created)
