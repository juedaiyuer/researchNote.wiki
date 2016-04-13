#git个人笔记#

**如何查看远程库与本地库之间的改动**

	git fetch //获取远程库最新信息
	git diff 本地库 远程库 


git pull 直接拉取远程库并且合并；实际上git fetch,git merge更安全些,可以在git fetch之后,查看更改情况.  


