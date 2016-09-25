#myBatis笔记(二)---优化配置#

##数据库配置优化##

连接数据库的配置单独放在一个properties文件中  

db.properties放置在src目录之下  

文件编写连接数据库需要使用到的数据库驱动，连接URL地址，用户名，密码  

	driver=com.mysql.jdbc.Driver
	url=jdbc:mysql://localhost:3306/your_databases
	name=root
	password=yourpassword


**conf.xml配置**

	<?xml version="1.0" encoding="UTF-8"?>
	<!DOCTYPE configuration PUBLIC "-//mybatis.org//DTD Config 3.0//EN" "http://mybatis.org/dtd/mybatis-3-config.dtd">
	<configuration>

		<!-- 引用db.properties配置文件 -->
		<properties resource="db.properties"/>
		<!-- 
		    development : 开发模式
		    work : 工作模式
		 -->
		<environments default="development">
		    <environment id="development">
		        <transactionManager type="JDBC" />
		        <!-- 配置数据库连接信息 -->
		        <dataSource type="POOLED">
		            <!-- value属性值引用db.properties配置文件中配置的值 -->
		            <property name="driver" value="${driver}" />
		            <property name="url" value="${url}" />
		            <property name="username" value="${name}" />
		            <property name="password" value="${password}" />
		        </dataSource>
		    </environment>
		</environments>
		
	</configuration>


##为实体类定义别名，简化sql映射xml文件中的引用##

	<!-- 插入用户数据 -->
	<delete id="addUser"  parameterType="juedaiyuer.entity.User">
		insert into user(name,age) values(#{name},#{age})
	</delete>

sql映射xml文件中引用的实体类,需要写上实体类的全类名(包名+类名),"juedaiyuer.entity.User",如果考虑到简化写法,譬如parameterType=_User;  

	<configuration>

	...

		<typeAliases>
			<typeAlias type="juedaiyuer.entity.User" alias="_User"/>
		</typeAliases>
	
	...

	</configuration>

**批量为某个包下的所有实体类设置别名**

	<!-- 配置实体类的别名，配置实体类别名的目的是为了在引用实体类时可以使用实体类的别名来代替实体类，达到简写的目的 -->
    <typeAliases>
        <!-- 为实体类me.gacl.domain.User配置一个别名_User -->
        <!-- <typeAlias type="juedaiyuer.entity.User" alias="_User"/> -->
        <!-- 为juedaiyuer.entity包下的所有实体类配置别名，MyBatis默认的设置别名的方式就是去除类所在的包后的简单的类名
        比如juedaiyuer.entity.User这个实体类的别名就会被设置成User
         -->
        <package name="juedaiyuer.entity"/>
    </typeAliases>


##解决字段名与实体类属性名不相同的冲突##

	CREATE TABLE orders(
		order_id INT PRIMARY KEY AUTO_INCREMENT,
		order_no VARCHAR(20), 
		order_price FLOAT
	);
	INSERT INTO orders(order_no, order_price) VALUES('aaaa', 23);
	INSERT INTO orders(order_no, order_price) VALUES('bbbb', 33);
	INSERT INTO orders(order_no, order_price) VALUES('cccc', 22);


##定义实体类##

	package juedaiyuer.entity;

	public class Order {
	
		private int id;
		private String orderNo;
		private float price;
		public int getId() {
			return id;
		}
		public void setId(int id) {
			this.id = id;
		}
		public String getOrderNo() {
			return orderNo;
		}
		public void setOrderNo(String orderNo) {
			this.orderNo = orderNo;
		}
		public float getPrice() {
			return price;
		}
		public void setPrice(float price) {
			this.price = price;
		}
		@Override
		public String toString() {
			return "Order [id=" + id + ", orderNo=" + orderNo + ", price=" + price + "]";
		}
	
	
	
	}


##编写SQL的xml映射文件##

	<?xml version="1.0" encoding="UTF-8" ?>
	<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
	<!-- 为这个mapper指定一个唯一的namespace，namespace的值习惯上设置成包名+sql映射文件名，这样就能够保证namespace的值是唯一的
	例如namespace="me.gacl.mapping.orderMapper"就是me.gacl.mapping(包名)+orderMapper(orderMapper.xml文件去除后缀)
	 -->
	<mapper namespace="juedaiyuer.mapping.orderMapper">
		
		<!-- 
		    根据id查询得到一个order对象，使用这个查询是查询不到我们想要的结果的，
		    这主要是因为实体类的属性名和数据库的字段名对应不上的原因，因此无法查询出对应的记录
		 -->
		<select id="getOrderById" parameterType="int" 
		    resultType="juedaiyuer.entity.Order">
		    select * from orders where order_id=#{id}
		</select>
		
		<!-- 
		    根据id查询得到一个order对象，使用这个查询是可以正常查询到我们想要的结果的，
		    这是因为我们将查询的字段名都起一个和实体类属性名相同的别名，这样实体类的属性名和查询结果中的字段名就可以一一对应上
		 -->
		<select id="selectOrder" parameterType="int" 
		    resultType="juedaiyuer.entity.Order>
		    select order_id id, order_no orderNo,order_price price from orders where order_id=#{id}
		</select>
		
		<!-- 
		根据id查询得到一个order对象，使用这个查询是可以正常查询到我们想要的结果的，
		这是因为我们通过<resultMap>映射实体类属性名和表的字段名一一对应关系 -->
		<select id="selectOrderResultMap" parameterType="int" resultMap="orderResultMap">
		    select * from orders where order_id=#{id}
		</select>
		<!--通过<resultMap>映射实体类属性名和表的字段名对应关系 -->
		<resultMap type="juedaiyuer.entity.Order" id="orderResultMap">
		    <!-- 用id属性来映射主键字段 -->
		    <id property="id" column="order_id"/>
		    <!-- 用result属性来映射非主键字段 -->
		    <result property="orderNo" column="order_no"/>
		    <result property="price" column="order_price"/>
		</resultMap>
		
	</mapper>


##source##

- [MyBatis学习总结(三)——优化MyBatis配置文件中的配置](http://www.cnblogs.com/xdp-gacl/p/4264301.html)


