
**IP**

- 4个字节,由4个8位域组成,称之为八位体,由两部分组成:网络号,主机号

	inet_addr()； //点分十进制->二进制
	inet_ntoa(); //二进制->点分十进制

	in_addr_t net; //32位IP地址数据类型,typedef unit32_t in_addr_t
	in_addr //点分十进制


**字节顺序与大小端问题**

- CPU数据处理类型有大端和小端
- 编写网络程序时需要注意大小端的转换
- 网络编程统一使用大端模式

*网络字节顺序与主机字节顺序的转换*
1. tonl()
2. htons()
3. ntohl()
4. ntohs()

*BSD Socket 网络编程API*

1. 创建socket对象
2. 绑定本地IP地址与端口
3. 监听网络
4. 客户端发起连接
5. 服务器接收连接
6. 读/写socket对象
7. TCP发送接收数据
8. 关闭socket对象

[TCP实现简单聊天程序](https://github.com/juedaiyuer/C_Research_note/tree/master/linux_advanced_programming/Demo/socket/sock_tcp_p_p_chat)


**网络调试工具**

1. tcpdump

2. netstat

显示以太网统计信息和所有协议的统计信息  
netstat -e -s  

s display networking statistics (like SNMP)  
SNMP 简单网络管理协议  

仅显示TCP和UDP的统计信息  
netstat -s -p tcp udp  

3. lsof

- 列举系统中已经被打开的文件



---

source:
杨宗德-Linux高级程序设计-13章-page:329(evernote pdf)
