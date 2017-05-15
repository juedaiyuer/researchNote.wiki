# Bazel个人笔记 #

类似于make工具  

## 1. 安装bazel ##

	# 添加bazel包源
    $ echo "deb [arch=amd64] http://storage.googleapis.com/bazel-apt stable jdk1.8" | sudo tee /etc/apt/sources.list.d/bazel.list
	$ curl https://storage.googleapis.com/bazel-apt/doc/apt-key.pub.gpg | sudo apt-key add -

	# 更新源并安装
	$ sudo apt-get update && sudo apt-get install bazel


    # tip 安装bazel的其它依赖的工具包
    sudo apt-get install pkg-config zip g++ zliblg-dev unzip

