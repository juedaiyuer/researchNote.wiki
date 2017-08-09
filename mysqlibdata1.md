# mysql的ibdata1 #

## ibdata1存了什么 ##

当你启用了 innodb_file_per_table，表被存储在他们自己的表空间里，但是共享表空间仍然在存储其它的 InnoDB 内部数据：

- 数据字典，也就是InnoDB表的元数据
- 变更缓冲区
- 双写缓冲区
- 撤销日志


检查表空间内容的方式是杰里米·科尔制作的InnoDB Ruby工具

- [jeremycole/innodb_ruby](https://github.com/jeremycole/innodb_ruby)



## source ##

- [mysql data文件夹下的ibdata1文件作用](http://blog.csdn.net/generalyy0/article/details/8242419)
- [mysql里的ibdata1文件](http://blog.csdn.net/u012104999/article/details/50467998)
- [MySQL ibdata1文件迁移](http://www.cnblogs.com/huolarry/p/5932679.html)
- [使用innodb_ruby探查Innodb索引结构](http://www.cnblogs.com/cnzeno/p/6322842.html)
- [MySQL · 引擎特性 · InnoDB 文件系统之文件物理结构 ](http://mysql.taobao.org/monthly/2016/02/01/)
- [innodb ruby的wiki](https://github.com/jeremycole/innodb_ruby/wiki)
