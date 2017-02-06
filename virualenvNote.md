#virtualenv#

同时开发多个应用程序，这些应用程序都会共用一个Python。如果应用A需要jinja2.7,而应用B需要jinjia2.6怎么办？  

这种情况下，每个应用可能需要各自拥有一套“独立”的Python运行环境。virtualenv就是用来为一个应用创建一套“隔离”的Python运行环境。  

用pip安装virtualenv

	$ sudo pip install virtualenv

假定我们要开发一个新的项目，需要一套独立的Python运行环境，可以这么做：  

创建一个目录

	$ mkdir myVirtualenv
    $ cd myVirtualenv

创建一个独立的python运行环境，命名为myvirtualpy

	$ virtualenv --no-site-packages myvirtualpy

命令virtualenv就可以创建一个独立的python运行环境，参数--no-site-packages,已经安装到系统Python环境中的所有第三方包都不会复制过来，就得到了一个不带任何第三方包的干净的Python运行环境  

    $ ls
    myvirtualpy

新建的Python环境被放在当前目录下的myvirtualpy目录，用source进入该环境

	$ source myvirtualpy/bin/activate
	(myvirtualpy) juedaiyuer@juedaiyuer:~/myVirtualenv$

注意到命令提示符变了，有个(myvirtualpy)前缀，表示当前环境是一个名为venv的Python环境。  

在myvirtualpy环境下，用pip安装的包都被安装到myvirtualpy这个环境下，系统Python环境不受任何影响。也就是说，venv环境是专门针对myproject这个应用创建的  

退出当前的Python环境

	$ deactivate


##原理##

virtualenv是如何创建“独立”的Python运行环境的呢？原理很简单，就是把系统Python复制一份到virtualenv的环境，用命令source venv/bin/activate进入一个virtualenv环境时，virtualenv会修改相关环境变量，让命令python和pip均指向当前的virtualenv环境。  




##source##

- [廖雪峰-virtualenv](http://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/001432712108300322c61f256c74803b43bfd65c6f8d0d0000)