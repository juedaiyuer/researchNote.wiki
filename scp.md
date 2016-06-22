#scp#

##上传本地文件到远程机器指定目录##

	sudo scp 文件 myserver@192.168.3.9:/tmp


**Permission denied**

需要查看传输目录的读写权限  

tmp的目录其它用户的读写---rwt

	drwxrwxrwt  2 root  root   4096 Jun 22 18:39 tmp/

##source##

- [scp命令](http://man.linuxde.net/scp)
