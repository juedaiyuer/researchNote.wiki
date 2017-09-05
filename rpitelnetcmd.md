# 远程登陆和使用树莓派命令行 #

进入路由器后台管理界面查看树莓派IP

默认用户：pi  
密码：raspberry  

## 树莓派设置ssh ##

- 在tf卡里建立一个ssh的空文档
- 在电脑上把文件夹选项找到进行设置-更改文件和文件夹的搜索选项
- 在文件夹的查看面板，查看面板上有个隐藏已知文件扩展名，前面已经勾选，取消勾选，点击确认。
- 之前命名的ssh,已经是ssh.txt
- 双击文件名，删除文件的后缀名，改为ssh

## window的远程桌面连接 ##

安装tightvncserver

    $ sudo apt-get install tightvncserver

安装xrdp

    $ sudo apt-get install xdrp;

重启服务

    $ sudo service xrdp restart

![raspberry/remotedesktopresp.PNG](https://github.com/juedaiyuer/my_images/blob/master/raspberry/remotedesktopresp.PNG)

## 使用工具 ##

没有固定，远程连接功能的就好

- putty



## source ##

- [玩转树莓派04——远程访问](http://www.jianshu.com/p/981520f10ed3)
- [远程登陆](http://blog.csdn.net/github_35160620/article/details/52108535)
- [树莓派学习系列3——树莓派的远程登录操作（图文)](http://blog.csdn.net/wait_for_taht_day5/article/details/51399755)
