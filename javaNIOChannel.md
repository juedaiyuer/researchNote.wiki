#NIO---Channel#

	package nio;

	import java.io.FileNotFoundException;
	import java.io.IOException;
	import java.io.RandomAccessFile;
	import java.nio.ByteBuffer;
	import java.nio.channels.FileChannel;

	public class channel {

		public static void main(String[] args) throws IOException {
			// TODO Auto-generated method stub
			RandomAccessFile aFile = new RandomAccessFile("/home/juedaiyuer/mycode/test/food_list.txt", "rw");
				FileChannel inChannel = aFile.getChannel();
				
				//分配一个新的字节缓冲区allocate
				ByteBuffer buf = ByteBuffer.allocate(48);
			
				int bytesRead = inChannel.read(buf);
				while(bytesRead != -1){
					System.out.println("Read" + bytesRead);
					buf.flip();
				
					while(buf.hasRemaining()){
						System.out.println((char) buf.get());
					}
				
					buf.clear();
					bytesRead = inChannel.read(buf);
				}
			
				aFile.close();
				 
		}

	}


##source##

- [Java NIO学习笔记之二-图解ByteBuffer](http://blog.csdn.net/baple/article/details/12749005)
