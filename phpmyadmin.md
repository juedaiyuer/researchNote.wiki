# phpmyadmin #

## ubuntu下的安装 ##

	sudo  apt-get install  phpmyadmin


系统在安装软件时，默认将软件安装在了/usr/share/下，所以你的phpmyadmin在/usr/share下可以找到

	juedaiyuer@juedaiyuer:/usr/share$ ls | grep 'phpmyadmin'

	juedaiyuer@juedaiyuer:/var/www/html$ sudo ln -s /usr/share/phpmyadmin phpmyadmin

直接删除/var/www/html/index文件，省去配置

## Q ##

使用配置文件中定义的控制用户连接失败  

使用的apt-get安装的phpmyadmin，检查配置文件发现，/usr/share/phpmyadmin下的config.inc.php实际上映射的是/etc/phpmyadmin/config.inc.php  

	sudo vim /etc/phpmyadmin/config.inc.php

控制用户的代码：

	$cfg['Servers'][$i]['controluser'] ='youruser';
	$cfg['Servers'][$i]['controlpass'] ='yourpass';

## source ##

- [Ubuntu安装phpmyadmin和配置](http://www.cnblogs.com/yxhblogs/p/5849670.html)
- [ubuntu安装phpmyadmin](http://jingyan.baidu.com/article/9113f81b24aa9a2b3214c721.html)
- [phpadmin 使用配置文件中定义的控制用户连接失败 解决方法 ](http://blog.csdn.net/klarclm/article/details/9078167)
