# ubuntu远程登录 #

网络-编辑连接-以太网（Ethernet,下面有一个有线连接）-选择IPV4 Settings-Method选项（Shared to other computers）-save  

等待后，会有连接成功提示  

connection information(查看网线端你的电脑的ip),我的这个是10.42.0.1（IPv4）  


## nmap ##

其实本质，搜寻树莓派的ip地址，最后还是通过arp命令搜索得到

    $ sudo apt-get install nmap

	$ nmap 10.42.0.1

	Starting Nmap 6.40 ( http://nmap.org ) at 2017-12-08 16:07 CST
	Nmap scan report for 10.42.0.1
	Host is up (0.00060s latency).
	Not shown: 995 closed ports
	PORT     STATE SERVICE
	53/tcp   open  domain
	80/tcp   open  http
	139/tcp  open  netbios-ssn
	445/tcp  open  microsoft-ds
	8080/tcp open  http-proxy

	$ sudo arp -a
	? (10.42.0.11) 位于 b8:27:eb:30:ae:22 [ether] 在 eth0
	? (192.168.1.1) 位于 9c:21:6a:6a:15:d6 [ether] 在 wlan0

## VNC ##

修改VNC Password

    $ vncpasswd

访问申请者，ubuntu本机安装VNC。也可以说本地端安装vncviewer







