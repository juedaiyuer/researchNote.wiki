# mysql账户 #

## 创建用户 ##


	CREATE USER 'username'@'host' IDENTIFIED BY 'passwd';


host指定该用户在哪个主机上可以登录，如果是本地用户可用localhost.如果想让该用户可以在任意远程主机登录，可以使用通配符%


## error ##

ERROR 1558 (HY000): Column count of mysql.user is wrong. Expected 42, found 37. Created with MySQL 50022, now running 50557. Please use mysql_upgrade to fix this error.  

升级不当导致

    $ mysql_upgrade -uroot -p

Could not create the upgrade info file '/home/juedaiyuer/winddata/mysql_upgrade_info' in the MySQL Servers datadir, errno: 13



## source ##

- [mysql 用户管理和权限设置](http://www.cnblogs.com/fslnet/p/3143344.html)
- [mysql grant授权](http://www.cnblogs.com/bethal/p/5512755.html)
