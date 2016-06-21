#数据库性能#

**影响性能的几个方面**

1. CPU,内存,磁盘IO
2. 服务器系统
3. 数据库存储引擎的选择(mysql的插件式存储引擎):MyISAM-不支持事务,表级锁；InnoDB-事务级存储引擎,完美支持行级锁,事务ACID特性
4. 数据库参数配置(4>>1+2+3)
5. 数据库结构设计和SQL语句


##CPU资源和可用内存大小##

计算密集型的应用,CPU资源影响整个系统的性能,成为系统的瓶颈  

热数据的大小远远超过可用内存大小,IO系统成为瓶颈  

网络:大量的数据被查询,memache,当缓存大量生效时,产生大量的网络传输  

升级IO子系统  

###如何选择CPU###

**我们的应用是否是CPU密集型**

更好的CPU,而不是更多的CPU  

当前版本不支持多CPU对同一SQL并发处理  

**系统的并发量如何**

Web类应用:核心数量比频率更重要  

64位使用32位的服务器版本  

**MyISAM**

索引---内存  
数据---OS  

**InnoDB**

内存,数据---内存  

##磁盘的配置和选择##

1. 使用传统机器硬盘
2. 使用RAID增强传统机器硬盘的性能
3. 使用固态存储SSD和PCIe卡
4. 使用网络存储NAS和SAN

**传统机器磁盘读取数据的过程**

1. 移动磁头到磁盘表面上的正确位置
2. 等待磁盘旋转,使得所需的数据在磁头之下
3. 等待磁盘旋转过去,所有所需要的数据都被磁头读出

访问时间(1+2)  
传输速度(3)  

**如何选择传统机器硬盘**

1. 存储容量
2. 传输速度
3. 访问时间
4. 主轴转速
5. 物理尺寸

###使用RAID增加传统机器磁盘的性能###

**RAID**

磁盘冗余队列的简称(Redundant Arrays of Independent Disk)  

把多个容量较小的磁盘组成一组容量更大的磁盘,并提供数据冗余来保证数据完整性的技术  


**RAID 0(Baidu)**

简单来说:多个磁盘串联到一起  

写入数据:可以并发的向多个磁盘中写入  

![RAID0](http://img.blog.csdn.net/20160618203648738)

**RAID 1**

磁盘镜像,原理是把一个磁盘的数据镜像到另一个磁盘上,也就是说数据在写入一个磁盘的同时,会在另一块闲置的磁盘上生成镜像文件,在不影响性能的情况下最大限度的保证系统的可靠性和可修复性  

![RAID1](http://img.blog.csdn.net/20160618203546636)


**RAID 5**

分布式奇偶校验磁盘阵列,把数据分散到多个磁盘上,任何一个盘数据失效,都可以从奇偶校验中重建.但是如果两个盘失效,则整个卷的数据都无法恢复  

**RAID 10**

分片的镜像,RAID1--->两组RAID1--->RAID0  

读写良好  

![RAID10](http://img.blog.csdn.net/20160619203508413)

![RAID选择](http://img.blog.csdn.net/20160619203623874)

RAID5出现磁盘损坏时,IO大幅下降,造成主从延迟问题  


###固态存储###

**设备**

- SSD
- PCI-E SSD

更好的随即读写能力  

更好的支持并发  

更容易损坏  

**SSD**

1. 使用SATA接口,可以替代传统磁盘而不需要任何改变(受限于接口的影响)
2. 同样支持RAID技术

**PCI-E SSD**

1. 无法使用SATA接口,需要独特的驱动和配置
2. 价格相对于SSD要贵,性能比SSD要好
3. 需要牺牲CPU和内存,提升IO性能

**固态存储的使用场景**

1. 适用于存在大量随机IO的场景
2. 解决单线程负载的IO瓶颈


###网络存储SAN和NAS###

外部文件存储设备加载到服务器上的方法  

**SAN:Storage Area Network**

通过光纤连接到服务器,设备通过块接口访问,服务器可以将其当做硬盘来使用  

大量顺序读写  


**NAS:Network Attached Storage**

使用网络连接,通过基于文件的协议如NFS或SMB来访问  


**适合场景**

顺序IO性能比较好,随即IO差强人意  

- 数据库备份


磁盘性能的限制:延迟,吞吐量  
网络性能的限制:延迟,带宽  
网络质量对性能的影响:丢包问题,网络风暴造成带宽被占满  


**建议**

1. 采用高性能和高带宽的网络接口设备和交换机,核心交换机采用万M
2. 对多个网卡进行绑定,增强可用性和带宽
3. 尽可能的进行网络隔离(不建议数据库暴露在外网环境,不安全)


##总结##

**CPU**

1. 64位的CPU一定要工作在64位的系统下
2. 对于并发比较高的场景CPU的数量比频率重要
3. 对于CPU密集型场景和复杂SQL则频率越高越好

**内存**

1. 选择主板所能使用的最高频率的内存
2. 内存的大小对性能很重要,所以尽可能的大

**IO子系统**

1. PCIe > SSD > Raid10 > 磁盘 > SAN(备份)


##操作系统因素##

**CentOS**

###参数优化###

**Linux性能优化大师**

**内核相关参数**
	
	/etc/sysctl.conf

	
	net.core.somaxconn=65535 每个端口监听队列的长度
	net.core.netdev_max_backlog=65535 
	net.ipv4.tcp_max_syn_backlog=65535

	#加快TCP连接的回收
	net.ipv4.tcp_fin_timeout=10 处理tcp连接的等待时间
	net.ipv4.tcp_tw_reuse=1
	net.ipv4.tcp_tw_recycle=1

	#tcp接受和发送缓冲区大小的默认值和最大值
	net.core.wmem_default=87380
	net.core.wmem_max=16777216
	net.core.rmem_default=87380
	net.core.rmem_max=16777216

	
	net.ipv4.tcp_keepalive_time=120
	net.ipv4.tcp_keepalive_intvl=30
	net.ipv4.tcp_keepalive_probes=3

	#linux内核参数中最重要的参数之一,用于定义单个共享内存段的最大值
	#参数设置的足够大,以便能在一个共享内存段下容纳下整个的Innodb缓冲池的大小
	#这个值的大小对于64位linux系统,可取的最大值为物理内存值-1byte,建议值为大于物理内存的一半；一般取值大于Innodb缓冲池的大小即可

	kernel.shmmax=4294967295

	
	#内存不足时会对性能产生比较明显的影响
	#Linux系统内存交换区
	#free -m 中的swap就是交换分区
	#mysql使用交换分区的争议:
	#Mysql完全禁用交换分区---1.降低操作系统的性能；2.容易造成内存溢出,崩溃,或都被操作系统kill掉
	#除非虚拟内存满,否则不要使用交换区

	vm.swappiness=0


**增加资源限制**
	
	/etc/security/limit.conf

	#Linux PAM,插入式认证模块的配置文件
	#打开文件数的限制

	*soft nofile 65535
	*hard nofile 65535

	# * 表示对所有用户有效
	#soft 当前系统生效的设置
	#hard 系统中所能设定的最大值
	#nofile 所限制的资源是打开文件的最大数目
	#保证可以打开足够多的文件句柄
	#重启操作系统生效


**磁盘性能优化**

	/sys/block/devname/queue/scheduler

	#磁盘调度策略

	echo <schedulername> /sys/block/devname/queue/scheduler

	echo deadline > /sys/block/sda/queue/scheduler


noop(电梯式调度策略),实现了一个FIFO队列,它像电梯的工作方法一样对IO请求进行组织,当有一个新的请求到来时,它将请求合并到最近请求之后,以此来保证请求同一介质.NOOP倾向于饿死读而有利于写,因此NOOP对于闪存,RAM,嵌入式系统是最好的选择  

deadline(截止时间调度策略),确保了在一个截止时间内服务请求,这个截止时间是可调整的,而默认读期限短于写期限.这样就防止了写操作因为不能被读取而饿死的现象,Deadline对数据库应用是最好的选择  

anticipatory(预料IO调度策略),本质于Deadline一样,但在最后一次读操作后,要等待6ms,才能继续进行对其它IO请求进行调度,它会在每6ms中插入一个新的IO操作,而会将一些小写入流合并成一个大写入流,用写入延迟换取最大的写入吞吐量.AS适合于写入较多的环境,比如文件服务器,AS对数据库环境表现较差  

###文件系统对性能的影响###

window:fat,ntfs(***)  

linux:ext3,ext4,xfs(***)  

**ext3/4系统挂载参数**

	/etc/fstab

	#日志策略
	data=writeback | ordered | journal

	noatiome,nodiratime

	/dev/sda1/ext4 noatime,nodiratime,data=writeback 11

	
##mysql本身性能影响##

插件式存储引擎  

![mysql体系结构](http://img.blog.csdn.net/20160620151553095)

frm后缀文件记录了表的结构  

###MyISAM###

mysql版本<5.5默认存储引擎  

MyISAM存储引擎表由MYD和MYI组成  

- 并发性与锁级别
- 表损坏修复
- 支持的索引类型
- 支持数据压缩

	check table tb_name
	repair table tb_name

	#命令
	myisampack 


**限制**

版本<5.0默认表大小为4G  

如存储大表则要修改MAX_Rows和AVG_ROW_LENGTH  

**适用场景**

1. 非事务型应用,比如数据仓库,报表类应用还有大多数不涉及到财务的应用
2. 可以对表进行压缩,对于只读报表这样的应用也很合适
3. 空间类应用


###Innodb###

版本5.5默认存储引擎  

使用表空间进行数据存储  

	innodb_file_per_table

	ON:独立表空间---tablename.ibd
	OFF:系统表空间---ibdataX


	mysql>show variables like 'innodb_file_per_table';

	mysql>set global innodb_file_per_table=off;

	
**如何选择系统表空间和独立表空间**

1. 系统表空间无法简单的收缩文件大小
2. 独立表空间可以通过optimize table命令收缩系统文件
3. 系统表空间会产生IO瓶颈
4. 独立表空间可以同时向多个文件刷新数据


**建议**

- 对Inoodb使用独立表空间


**表转移的步骤**

把原来存在于系统表空间中的表转移到独立表空间的办法  

1. 使用mysqldump导出所有数据库表数据
2. 停止MYSQL服务,修改参数,并删除Innodb相关文件
3. 重启MYSQL服务,重建Innodb系统表空间
4. 重新导入数据

**系统表空间**

- Innodb数据字典信息
- undo回滚段

**特性**

- Innodb是一种事务性存储引擎
- 完全支持事务的ACID特性
- Redo log和Undo log
- 支持行级锁
- 行级锁可以最大程度的支持并发
- 行级锁是由存储引擎层实现的
- Inodb状态检测



	show variables like 'innodb_log_buffer_size';

	ib_logfile文件

	show variables like 'innodb_log_files_in_group';

	show engine innodb status 状态检测
	

**锁**
	
- 锁的主要作用是管理共享资源的并发访问
- 实现事务的隔离性

**锁的类型**

1. 共享锁(读锁)
2. 独占锁(写锁)


**锁的粒度**

- 表级锁
- 行级锁

	lock table tablename write; 表级锁


**阻塞和死锁**

	
**innodb适合于大多数OLTP应用**


###CSV存储引擎###

1. 数据以文本方式存储在文件中
2. .csv文件存储表内容
3. .csm文件存储表的元数据如表状态和数据量
4. .frm文件存储表结构信息

**特点**
1. 以CSV格式进行数据存储
2. 所有列必须都是不能为NULL的
3. 不支持索引,不适合大表,不适合在线处理
4. 可以对数据文件直接编辑
	
	1,"aaa","bbb"
	2,"ccc","ddd"

	mysql> create table mycsv(id int,c1 varchar(10),c2 char(10)) engine=csv;
	ERROR 1178 (42000): The storage engine for the table doesn't support nullable columns

	mysql> create table mycsv(id int not null,c1 varchar(10) not null,c2 char(10) not null) engine=csv; 

	#表刷新操作,重新读取表
	mysql> flush tables; 
		
	#不支持建立索引
	mysql> create index idx_id on mycsv(id);
	ERROR 1069 (42000): Too many keys specified; max 0 keys allowed

	
**适用场景**

1. 适合做为数据交换的中间表
2. 电子表格--->CSV文件--->MySQL数据目录
3. 数据--->CSV文件--->其它web程序


###Archive引擎###

**文件系统存储特点**

1. 以zlib对表数据进行压缩,磁盘IO更少
2. 数据存储在ARZ为后缀的文件中

**特点**

1. 只支持insert和select操作
2. 只允许在自增ID列上加索引

	mysql> create table myarchive(id int auto_increment not null,c1 varchar(20),c2 char(10), key(id)) engine=archive; 
	
	#文件系统中的存储

	-rw-r----- 1 mysql mysql  8696 Jun 20 18:11 myarchive.ARZ
	-rw-r----- 1 mysql mysql  8608 Jun 20 18:11 myarchive.frm 

	mysql> insert into myarchive(c1,c2) values('aa','bb'),('cc','dd');

	#不支持删除delete操作
	mysql> delete from myarchive where id=1; 
	ERROR 1031 (HY000): Table storage engine for 'myarchive' doesn't have this option 

	#不支持更新update操作
	mysql> update myarchive set c1='aaa' where id=1;
	ERROR 1031 (HY000): Table storage engine for 'myarchive' doesn't have this option 

**使用场景**

1. 日志和数据采集类应用

###Memory存储引擎###

**文件系统存储特点**

也称之为HEAP存储引擎,所以数据保存在内存中  

mysql重启之后,表数据会丢失,表结构存在  

**功能特点**

1. 支持HASH索引和BTree索引
2. 等值查找---HASH索引
3. 范围查找---BTree索引
4. 所有字段都为固定长度 varchar(10)=char(10)
5. 不支持BLOG和TEXT等大字段
6. 使用表级锁
7. 表的最大大小由max_heap_table_size参数决定,修改后对已存在的表无效,需要重建

	mysql> create table mymemory(id int,c1 varchar(10),c2 char(10),c3 text) engine=memory;
	ERROR 1163 (42000): The used table type doesn't support BLOB/TEXT columns 

	mysql> create table mymemory(id int,c1 varchar(10),c2 char(10)) engine=memory;

	#文件系统存储
	-rw-r----- 1 mysql mysql  8608 Jun 20 18:33 mymemory.frm

	#建立索引
	mysql> create index idx_c1 on mymemory(c1); 
	mysql> create index idx_c2 using btree on mymemory(c2); 

	mysql> show index from mymemory\G;

	mysql> show table status like 'mymemory'\G;

**使用场景**

1. 用于查找或者是映射表,例如邮编和地区的对应表
2. 用于保存数据分析中产生的中间表
3. 用于缓存周期性聚合数据的结果表

**memory数据易丢失,所以要求数据可再生**

###容易混淆的概念###

**临时表**

**系统使用临时表**

1. 超过限制使用Myisam临时表
2. 未超限制使用memory表

create temporary table 建立的临时表  


###Federated存储引擎###

**特点**

1. 提供了访问远程mysql服务器上表的方法
2. 本地不存储数据,数据全部放到远程服务器上
3. 本地需要保存表结构和远程服务器的连接信息

**使用**

1. 默认禁止,启用需要在启动时增加federated参数

	mysql://user_name[:password]@host_name[:port_num]/db_name/tbl_name

	mysql> show engines\G;


	my.cnf
	federated=1 
	
	
**如何选择正确的存储引擎参考条件**

1. 事务
2. 备份
3. 崩溃恢复
4. 存储引擎的特性

建议:不要混合使用存储引擎  


##Mysql配置##

**命令行参数**

	mysqld_safe --datadir=/data/sql_data	

**配置文件**
	/etc/my.cnf (centos)
	/etc/mysql/my.cnf(Debian)

	#mysql读取配置文件的顺序
	mysqld --help --verbose | grep -A 1 'Default options'

	Default options are read from the following files in the given order:
	/etc/my.cnf /etc/mysql/my.cnf /data/mysqld/etc/my.cnf ~/.my.cnf

**全局参数**

	set global 参数名=参数值;
	set @@global.参数名:=参数值;

**会话参数**

	set [session] 参数名=参数值;
	set @@session.参数名:=参数值;

**内存配置相关参数**

	#确定MySQL的每个连接使用的内存
	#为每一个线程所分配,当有很多连接的时候,占据内存几倍的数量
	sort_buffer_size
	join_buffer_size
	read_buffer_size(n*4k)
	read_rnd_buffer_size 索引
	
	#确定需要为操作系统保留多少内存
	
	#如何为缓存池分配内存
	#影响了innodb的性能,延迟写入的功能
	#总内存-(每个线程所需要的内存*连接数)-系统保留内存
	Innodb_buffer_pool_size

	#myisam引擎的配置
	key_buffer_size

	#myisam表索引所占用的空间大小
	select sum(index_lengt) from information_schema.tables where engine='myisam'
	
	#mysql的系统表还在使用myisam存储引擎

	
**IO相关配置参数**

	innodb_log_file_size
	innodb_log_files_in_group

	#32M~128M
	innodb_log_buffer_size 事务日志缓冲区大小

	#0:每秒进行一次log写入cache,并flush log到磁盘
	#1[默认]:在每次事务提交执行log写入cache,并flush log到磁盘
	#2[建议]:每次事务提交,执行log数据写入到cache,每秒执行一次flush log到磁盘
	innodb_flush_log_at_trx_commit 
	
	innodb_flush_method=O_DIRECT
	
	innodb_file_per_table=1 建立单独表空间(强烈建议)

	innodb_doublewrite=1 双写缓存

事务日志总大小=innodb_log_files_in_group*innodb_log_file_size  

[选择合适的innodb_log_file_size](http://imysql.cn/node/84)

	#OFF:每次写操作后刷新键缓冲中的脏块到磁盘
	#ON:只对在键表时指定了delay_key_write选项的表使用延迟刷新
	#ALL:对所有Myisam表都使用延迟键写入
	delay_key_write 


**安全配置**

	expire_logs_days 指定自动清理binlog的天数
	max_allowed_packet 控制Mysql可以接受的包的大小
	skip_name_resolve 禁用DNS查找
	sysdate_is_now 确保sysdate()返回确定性日期
	read_only 禁止非super权限的用户写权限
	skip_slave_start 禁用slave自动恢复
	sql_mode 设置MySQL所使用的SQL模式

		strict_trans_tables
		no_engine_subtitution
		no_zero_data
		no_zero_in_date
		only_full_group_by

**其它配置**

	sync_binlog 控制Mysql如何向磁盘刷新binlog
	
	#一起使用的两个参数
	#控制内存临时表大小
	tmp_table_size
	max_heap_table_size

	max_connections 控制允许的最大连接数


**数据库设计对性能的影响**

1. 过分的反范式化为表建立太多的列
2. 过分的范式化造成太多的表关联
3. 在OLTP环境中使用不恰当的分区表
4. 使用外键保证数据的完整性

**性能优化顺序**

1. 数据库结构设计和SQL语句
2. 数据库存储引擎的选择和参数配置
3. 系统选择及优化
4. 硬件升级



---

##source##

1. [iMySQL---专注MySQL十余年](http://imysql.cn/)


	
		

