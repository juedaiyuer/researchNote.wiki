# 树莓派3 搭建基于LAMP的web服务器 #

## 安全性 ##

首先要让树莓派的安全等级更高一些。这个镜像中的系统有默认的用户名和密码，连上外网后，任何人都可以登陆，然后随意使用这个树莓派。

更改密码，在登陆后输入
    passwd

或者是添加一个账户
    sudo useradd -m user1
    sudo passwd user1

新账户必须被加入到特定的用户组，才能有pi账户的某些权限

更改配置文件

    $ sudo vim /etc/group

浏览整个文件，找到pi所在的哪一行，然后把,user1加到行尾

    adm:x:4:pi,user1

重要的地方在于，如果一个帐户不在admin那一行，这个帐户就不能使用sudo，从而不能进行任何系统管理 。当然，如果你想要添加一个帐户，然后不给管理权限，那么就不用改动/etc/group文件。

## source ##

- [在树莓派上搭建LAMP服务](http://shumeipai.nxez.com/2013/10/13/install-and-config-lamp.html)
