# scp #

    sudo scp -r 远程主机名@ip:目录 本地目录

## 上传本地文件到远程机器指定目录 ##

	sudo scp 文件 myserver@192.168.3.9:/tmp

## 命令参数 ##

	-p 保留原文件的修改时间，访问时间和访问权限

## 问题 ##

**Permission denied**

需要查看传输目录的读写权限  

tmp的目录其它用户的读写---rwt

	drwxrwxrwt  2 root  root   4096 Jun 22 18:39 tmp/

## source ##

- [scp命令](http://man.linuxde.net/scp)
- [每天一个linux命令（60）：scp命令](http://www.cnblogs.com/peida/archive/2013/03/15/2960802.html)
