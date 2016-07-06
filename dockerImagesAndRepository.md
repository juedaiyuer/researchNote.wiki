#Docker镜像和仓库笔记#

Docker镜像是由文件系统叠加而成的,最底端是一个引导文件系统-bootfs

	$ sudo docker run -i -t --name test ubuntu /bin/bash

>本地镜像都保存在宿主机/var/lib/docker
	
	#拉取ubuntu仓库中的所有内容
	$ sudo docker pull ubuntu


