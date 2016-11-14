#dpkg#

	dpkg -l 查看当前系统中已经安装的软件包的信息
	dpkg -L （软件包名称）查看系统中已经安装的软件文件的详细列表
	dpkg -s 查看已经安装的指定软件包的详细信息
	dpkg -S 查看系统中的某个文件属于那个软件包;
	dpkg -i *.deb文件的安装
	dpkg -r *.deb文件的卸载;
	dpkg -P 彻底的卸载 包括软件的配置文件等等
	查看没有安装的deb包命令
	dpkg -c 查询deb包文件中所包含的文件 rpm -qlp
	dpkg -I 查询deb包的详细信息


##update-alternatives命令##

update-alternatives是dpkg的实用工具，用来维护系统命令的符号链接，以决定系统默认使用什么命令
