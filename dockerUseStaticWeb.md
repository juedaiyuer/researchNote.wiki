#Docker使用---静态网站测试#

##Dockerfile##

	#为Nginx Dockerfile创建一个目录
	$ mkdir sample
	$ cd sample
	$ touch Dockerfile

    #获取Nginx配置文件
    $ cd sample
    $ mkdir nginx && cd nginx
    $ wget https://raw.githubusercontent.com/jamtur01/dockerbook-code/master/code/5/sample/nginx/global.conf
    $ wget https://raw.githubusercontent.com/jamtur01/dockerbook-code/master/code/5/sample/nginx/nginx.conf
    $ cd ..
