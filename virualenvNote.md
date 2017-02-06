#virtualenv#

同时开发多个应用程序，这些应用程序都会共用一个Python。如果应用A需要jinja2.7,而应用B需要jinjia2.6怎么办？  

这种情况下，每个应用可能需要各自拥有一套“独立”的Python运行环境。virtualenv就是用来为一个应用创建一套“隔离”的Python运行环境。  

用pip安装virtualenv

	$ sudo pip install virtualenv

假定我们要开发一个新的项目，需要一套独立的Python运行环境，可以这么做：  

创建一个目录

	$ mkdir myVirtualenv
    $ cd myVirtualenv



##source##

- [廖雪峰-virtualenv](http://www.liaoxuefeng.com/wiki/0014316089557264a6b348958f449949df42a6d3a2e542c000/001432712108300322c61f256c74803b43bfd65c6f8d0d0000)