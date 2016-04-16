#git个人笔记#

**如何查看远程库与本地库之间的改动**

	git fetch //获取远程库最新信息
	git diff 本地库 远程库 


git pull 直接拉取远程库并且合并；实际上git fetch,git merge更安全些,可以在git fetch之后,查看更改情况.  

**解决每一次push需要输入username password; wiki;http clone的情景**

	git config --global credential.helper cache
	git config --global credential.helper 'cache --timeout=3600'


**使用命令查看git的配置文件**

	git config --local -e

	--local 查看仓库级的config
	
