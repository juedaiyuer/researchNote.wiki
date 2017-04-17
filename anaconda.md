# Anaconda使用笔记 #


使用清华大学开源软件镜像站下载较快

- [Anaconda 镜像使用帮助](https://mirrors.tuna.tsinghua.edu.cn/help/anaconda/)

bash你下载的文件名称，比如下面的命令

    $ bash Anaconda3-4.3.1-Linux-x86_64.sh

对于Mac、Linux系统，Anaconda安装好后，实际上就是在主目录下多了个文件夹（~/anaconda）而已，Windows会写入注册表。  

配置  

	sudo gedit ~/.bashrc

在文件末尾处添加

	export PATH="/home/juedaiyuer/anaconda3/bin:$PATH"

	$ source ~/.bashrc

检查是否配置成功

    $ conda --version
    conda 4.3.14

TUNA 还提供了 Anaconda 仓库的镜像，运行以下命令:

    conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
    conda config --set show_channel_urls yes

    $ python
    Python 3.6.0 |Anaconda 4.3.1 (64-bit)| (default, Dec 23 2016, 12:22:00) 
    [GCC 4.4.7 20120313 (Red Hat 4.4.7-1)] on linux
    Type "help", "copyright", "credits" or "license" for more information.


## conda的包管理 ##


## jupyter notebook ##

	~/anaconda3/bin$ jupyter-notebook

或者

	$ ipython notebook

## source ##

- [Anaconda使用总结](http://python.jobbole.com/86236/)