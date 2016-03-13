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


##系统启动流程##



  
  


