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

- 永久表空间
- 临时表空间
- UNDO表空间


##source##

- imooc

	




