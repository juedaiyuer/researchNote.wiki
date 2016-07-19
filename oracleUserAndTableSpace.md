#用户和表空间#

##系统用户##

- sys,system (权限:sys > system)
- sysman
- scott (默认密码:tiger)

	[username/password] [@server] [as sysdba|sysoper] 登录命令


##查看登录用户##

	show user

	dba_users 数据字典

	#启动scott用户
	alter user username account unlock


##表空间分类##

- 永久表空间(永久存储的表/视图等)
- 临时表空间(数据库操作中中间执行的过程, 完了自行删除将不永久保存)
- UNDO表空间(保存事务所修改的旧值,修改前的数据,利于撤销等方便回滚)

##查看用户的表空间##

	#数据字典
	dba_tablespaces,user_tablespaces

	dba_users,user_users

	#设置用户的默认或临时表空间
	ALTER USER username DEFAULT|TEMPORARY TABLESPACE tablespace_name

	



##source##

- imooc

	




