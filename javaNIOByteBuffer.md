#NIO-ByteBuffer#

正常的应用场景是：往ByteBuffer里写一些数据，然后flip()，然后再读出来  


##创建ByteBuffer##


	ByteBuffer buffer = ByteBuffer.allocate(n);

	
##flip##

	// 将缓存区准备为数据传出状态
	buffer.flip()

##清除缓冲区##

	buffer.clear();

##套接字通道（信道）读写数据##

	// 读取数据
	int bytesRead = socketChannel.read(buffer);

	//写入数据
	socketChannel.write(buffer);


	
