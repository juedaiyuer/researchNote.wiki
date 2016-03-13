#Linux基础#

[Linux服务器基础](http://study.163.com/course/courseMain.htm?courseId=788001)

##分区##

/dev/cdrom 光驱  
/dev/sda scsi硬盘  

**例子**

1. /dev/sda1 第一块scsi硬盘的第一个分区  
2. /dev/sdb2 第二块scsi硬盘的第二个分区
3. /dev/sda7 第一块scsi硬盘的第三个逻辑分区
4. /dev/sdb4 第二块scsi硬盘的第四个主分区或扩展分区

>sd后的英文意义为：第几块硬盘；分区规则:1~3为主分区，4为扩展分区，5之后为逻辑分区,逻辑分区在扩展分区里  

CentOS  

计算机通讯的前提：同一网段  
虚拟机在本机上建立虚拟网卡  
Vmnet1 Host-only  
Vmnet8 NAT  

---

##安装##

1. 默认流
2. 自定义（create custom layout）

swap分区，内存不够，硬盘预留的空间充当内存使用,即虚拟内存  
根分区/ ext3  
boot分区 启动文件  
LVM 逻辑卷  

GRUB boot loader 安装到了/dev/sda中  

**桌面程序**

1. Gnome

软件包定制 1.Development Tools 

6个字符界面，1个图形界面    
ctrl+alt+F1/F2/F3... 图形到字符界面  
字符到图形 alt+Fn  
  
##常用命令##

/etc/passwd 保存账户的文件,只不过密码信息用x所替代  
命令:写好的程序放置在 /bin ,一个可执行程序  

more:结果一页一页的查看  
cd - :切换最近使用的两次目录,相当于CS游戏里面的换武器操作...    
ctrl+c:强制中断  
jobs:查看后台  
service:统一管理的一种服务管理器 /etc/rc.d/init.d 目录下的服务   

##系统启动流程##

1. bios找到磁盘上的mbr主引导扇区(512个字节)
2. 通过grub界面选择相应的启动内核
3. 读取kernel内核文件-/boot/vmlinuz-*
4. 读取init的镜像文件-/boot/initrd-*(系统启动镜像文件)
5. init读取 /etc/inittab
6. 读取启动级别(id:3:initdefault)
7. 读取/etc/rc.d/rc.sysinit,完成时钟设置,主机名的设置,分区表的挂载(/etc/fstab)...
8. 读取/etc/rc.d/rc脚本,通过该脚本吸收的级别,然后启动/etc/rc.d/rc3.d下所有以s开头的服务,不启动该目录下以K开头的服务
9. 进入登录界面

>chkconfig --level 3 服务名 on ;手动修改开机启动的程序./etc/rc.d/rc(level_number).d

  
  


