# 文章缩略图 #

## 开启缩略功能 ##

在主题的functions.php中，添加一段代码，代码如下：

    add_theme_support( 'post-thumbnails' );
 
如果你仅想让文章信息开启缩略图功能，则使用以下代码：

    add_theme_support('post-thumbnails', array('post'));

如果你仅想让页面信息开启缩略图功能，则使用以下代码：

    add_theme_support('post-thumbnails', array('page'));

## source ##

- [WordPress主题开发：开启文章缩略图功能](https://www.cnblogs.com/tinyphp/p/6359167.html?utm_source=itdadao&utm_medium=referral)
