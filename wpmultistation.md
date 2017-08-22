# wp 多站点 # 

## 开启步骤 ##

打开WordPress的根目录下的wp-config.php文件，在

	require_once(ABSPATH . 'wp-settings.php');

前面加上以下代码：

	define('WP_ALLOW_MULTISITE',true);

进入WordPress后台，”工具”-> 点击”配置网络”  

将以下内容加入到在/var/www/html/的wp-config.php文件，加在/* 到此为止，别再修改了！开始写博客吧。 */这行上方：  

	define('MULTISITE', true);
	define('SUBDOMAIN_INSTALL', false);
	define('DOMAIN_CURRENT_SITE', '47.92.97.87');
	define('PATH_CURRENT_SITE', '/');
	define('SITE_ID_CURRENT_SITE', 1);
	define('BLOG_ID_CURRENT_SITE', 1);
	/* That's all, stop editing! Happy blogging. */

将这些加入您位于/var/www/html/的.htaccess文件，替换其他WordPress规则：

	RewriteEngine On
	RewriteBase /
	RewriteRule ^index\.php$ - [L]

	# add a trailing slash to /wp-admin
	RewriteRule ^([_0-9a-zA-Z-]+/)?wp-admin$ $1wp-admin/ [R=301,L]

	RewriteCond %{REQUEST_FILENAME} -f [OR]
	RewriteCond %{REQUEST_FILENAME} -d
	RewriteRule ^ - [L]
	RewriteRule ^([_0-9a-zA-Z-]+/)?(wp-(content|admin|includes).*) $2 [L]
	RewriteRule ^([_0-9a-zA-Z-]+/)?(.*\.php)$ $2 [L]
	RewriteRule . index.php [L]

## 小记 ##

管理网络：雪艳烟痕

## source ##

- [WordPress多站点（WPMU）的创建](http://www.smyx.net/create-wpmu.html)
