# Windows下anaconda的使用tensorflow #

命令行anaconda prompt  

输入清华仓库镜像

    conda config --add channels https://mirrors.tuna.tsinghua.edu.cn/anaconda/pkgs/free/
    conda config --set show_channel_urls yes

同样在Anaconda Prompt中利用Anaconda创建一个python3.5的环境，环境名称为tensorflow ，输入下面命令：

    conda create -n tensorflow python=3.5

安装tensorflow1.1.0版本

    pip install tensorflow==1.1.0
