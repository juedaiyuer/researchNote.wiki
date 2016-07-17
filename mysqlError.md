#mysql---error笔记#

##error-2002##

	ERROR 2002 (HY000): Can't connect to local MySQL server through socket '/tmp/mysql.sock' (2) 


###故障分析

    netstat -ntlp  | grep 3306


##MySQL Community Server 5.7.13 did not start. Please check logs for more details##



