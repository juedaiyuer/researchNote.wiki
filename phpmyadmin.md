# phpmyadmin #

## ubuntu下的安装 ##

	sudo  apt-get install  phpmyadmin

系统在安装软件时，默认将软件安装在了/usr/share/下，所以你的phpmyadmin在/usr/share下可以找到

	juedaiyuer@juedaiyuer:/usr/share$ ls | grep 'phpmyadmin'

	juedaiyuer@juedaiyuer:/var/www/html$ sudo ln -s /usr/share/phpmyadmin phpmyadmin

直接删除/var/www/html/index文件，省去配置

## 源代码安装 ##

将代码放到phpmyadmin目录中

    mkdir phpmyadmin

可以使用命令下载

    wget https://files.phpmyadmin.net/phpMyAdmin/4.7.4/phpMyAdmin-4.7.4-all-languages.zip

配置phpmyadmin远程连接mysql数据库  

修改/libraries/config.default.php文件  

阿里云环境需要设置虚拟主机  

    ln -s /usr/share/phpmyadmin /var/www/html

更换用户组 -h参数是更换软连接的用户和用户组

    chown -h www-data:www-data phpmyadmin


## Q ##

使用配置文件中定义的控制用户连接失败  

使用的apt-get安装的phpmyadmin，检查配置文件发现，/usr/share/phpmyadmin下的config.inc.php实际上映射的是/etc/phpmyadmin/config.inc.php  

	sudo vim /etc/phpmyadmin/config.inc.php

控制用户的代码：

	$cfg['Servers'][$i]['controluser'] ='youruser';
	$cfg['Servers'][$i]['controlpass'] ='yourpass';

### 错误码1045 ###

错误码1045无法登录MySQL服务器

用户名或密码错误


## source ##

- [Ubuntu安装phpmyadmin和配置](http://www.cnblogs.com/yxhblogs/p/5849670.html)
- [ubuntu安装phpmyadmin](http://jingyan.baidu.com/article/9113f81b24aa9a2b3214c721.html)
- [phpadmin 使用配置文件中定义的控制用户连接失败 解决方法 ](http://blog.csdn.net/klarclm/article/details/9078167)
