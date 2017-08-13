# apache conf #

## question ##

	AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message

	#解决方法 sudo vim /etc/apache2/apache2.conf
	#Server Name
	ServerName 127.0.0.1 

	#sudo service apache2 restart

ServerName：设置服务器用于辨识自己的主机名和端口号。

