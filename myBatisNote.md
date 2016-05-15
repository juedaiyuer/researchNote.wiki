#myBatis笔记#

##添加相应的jar包##

##创建数据库和表##

	create database if not exists mybatis; 创建mybatis数据库
	use mybatis;
	CREATE TABLE user(id INT PRIMARY KEY AUTO_INCREMENT,name VARCHAR(20),age INT) ENGINE=InnoDB DEFAULT CHARSET=utf8;

	INSERT INTO user(name,age) VALUES("闻人牧月",21);
	INSERT INTO user(name,age) VALUES("林浣溪",23);

##使用Mybatis查询表中的数据##

###添加Mybatis的配置文件###

	conf.xml

**定义表所对应的实体类**

	package juedaiyuer.entity;

	//数据库中user表所对应的实体类

	public class User {
	
		private int id;
		private String name;
		private int age;
		public int getId() {
			return id;
		}
		public void setId(int id) {
			this.id = id;
		}
		public String getName() {
			return name;
		}
		public void setName(String name) {
			this.name = name;
		}
		public int getAge() {
			return age;
		}
		public void setAge(int age) {
			this.age = age;
		}
		@Override
		public String toString() {
			return "User [id=" + id + ", name=" + name + ", age=" + age + "]";
		}

	}


**定义操作user表的sql映射文件userMapper.xml**

	<?xml version="1.0" encoding="UTF-8" ?>
	<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
	<!-- 为这个mapper指定一个唯一的namespace，namespace的值习惯上设置成包名+sql映射文件名(去掉后缀)，这样就能够保证namespace的值是唯一的

	 -->
	<mapper namespace="juedaiyuer.mapping.userMapper">
		<!-- 在select标签中编写查询的SQL语句， 设置select标签的id属性为getUser，id属性值必须是唯一的，不能够重复
		使用parameterType属性指明查询时使用的参数类型，resultType属性指明查询返回的结果集类型
		resultType="juedaiyuer.entity.User"就表示将查询结果封装成一个User类的对象返回
		User类就是users表所对应的实体类
		-->
		<!-- 
		    根据id查询得到一个user对象
		 -->
		<select id="getUser" parameterType="int" 
		    resultType="juedaiyuer.entity.User">
		    select * from user where id=#{id}
		</select>
	</mapper>


**测试代码**

	package juedaiyuer.test;

	import java.io.InputStream;
	import java.sql.Connection;

	import org.apache.ibatis.session.Configuration;
	import org.apache.ibatis.session.ExecutorType;
	import org.apache.ibatis.session.SqlSession;
	import org.apache.ibatis.session.SqlSessionFactory;
	import org.apache.ibatis.session.SqlSessionFactoryBuilder;
	import org.apache.ibatis.session.TransactionIsolationLevel;

	import juedaiyuer.entity.User;

	public class Test {
		public static void main(String[] args) {
			//mybatis的配置文件
		
			String resource = "conf.xml";
		
			//使用类加载器加载mybatis的配置文件及其相关联的映射
		
			InputStream is = Test.class.getClassLoader().getResourceAsStream(resource);
		
			//构建sqlSession的工厂
		
			SqlSessionFactory sessionFactory = new SqlSessionFactoryBuilder().build(is);
		
			SqlSession session = sessionFactory.openSession();
			String statement = "juedaiyuer.mapping.userMapper.getUser";
			User user = (User) session.selectOne(statement, 1);
			System.out.println(user);

			session.close();
		}

	}


##Mybatis的CURD##


**工具类MyBatis**

	package juedaiyuer.util;

	import java.io.InputStream;

	import org.apache.ibatis.session.SqlSession;
	import org.apache.ibatis.session.SqlSessionFactory;
	import org.apache.ibatis.session.SqlSessionFactoryBuilder;

	public class MyBatisUtil {
	
		//获取SqlSessionFactory
		public static SqlSessionFactory getSqlSessionFactory()
		{
			String resource = "conf.xml";
			InputStream is = MyBatisUtil.class.getClassLoader().getResourceAsStream(resource);
			SqlSessionFactory factory = new SqlSessionFactoryBuilder().build(is);
			return factory;
		}
	
		//获取SqlSession
		public static SqlSession getSqlSession()
		{
			return getSqlSessionFactory().openSession();
		}
	
		//选择是否自动提交
		public static SqlSession getSqlSession(boolean isAutoCommit)
		{
			return getSqlSessionFactory().openSession(isAutoCommit);
		}
	
	}


**MyBatis对表执行操作---基于XML实现**

	package juedaiyuer.test;

	import java.util.List;

	import org.apache.ibatis.session.SqlSession;

	import juedaiyuer.entity.User;
	import juedaiyuer.util.MyBatisUtil;

	import org.junit.Test;

	//MyBatis的CURD---基于XML实现


	public class junitTest {
	
		@Test
		public void testAdd()
		{
			//设定自动提交事务,不用进行sqlSession.commit()操作
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			String statement = "juedaiyuer.mapping.userMapper.addUser"; //映射sql的标识字符串
			User user = new User();
	//		user.setName("王九九");
	//		user.setAge(20);
		
			user.setName("小红帽");
			user.setAge(20);
		
			//执行插入操作
			int retResult = sqlSession.insert(statement,user);
			sqlSession.close();
			System.out.println(retResult);
		}
	
		@Test
		public void testUpdate()
		{
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			String statement = "juedaiyuer.mapping.userMapper.updateUser"; //映射sql的标识字符串
			User user = new User();
			user.setId(4);
			user.setName("王九九");
			user.setAge(21);
			//执行更改操作
			int retResult = sqlSession.update(statement,user);
		
			sqlSession.close();
			System.out.println(retResult);
		
		}
	
		@Test
		public void testDelete()
		{
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			String statement = "juedaiyuer.mapping.userMapper.deleteUser"; //映射sql的标识字符串
		
			int retResult = sqlSession.update(statement,5);
		
			sqlSession.close();
			System.out.println(retResult);
		}
	
		//未测试通过
		public void testGetAll()
		{
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			String statement = "juedaiyuer.mapping.userMapper.getAllUsers"; //映射sql的标识字符串
		
			List<User> UserList = sqlSession.selectList(statement);
		
			sqlSession.close();
			System.out.println(UserList);
		
		}
	}


**MyBatis对表执行操作---基于注解实现**

	package juedaiyuer.mapping;

	import java.util.List;

	import org.apache.ibatis.annotations.Delete;
	import org.apache.ibatis.annotations.Insert;
	import org.apache.ibatis.annotations.Select;
	import org.apache.ibatis.annotations.Update;

	import juedaiyuer.entity.User;

	/**
	 * @author  juedaiyuer
	 * 
	 * 1. 定义sql映射的接口,使用注解方法执行SQL
	 * 
	 * */

	public interface UserMapperI {
	
		//使用insert注解指明add方法要执行的SQL
		@Insert("insert into user(name,age) values (#{name},#{age})")
		public int add(User user);
	
		@Delete("delete from user where id = #{id}")
		public int deleteById(int id);
	
		@Update("update user set name=#{name},age=#{age} where id=#{id}")
		public int update(User user);
	
		@Select("select * from user where id = #{id}")
		public User getById(int id);
	
		@Select("select * from user ")
		public List<User> getAll();
	
	}

>不需要编写实现类,由mybatis动态创建
>需要在conf.xml注册这个映射接口

	 <mapper class="juedaiyuer.mapping.UserMapperI"/>


	package juedaiyuer.test;

	import java.util.List;

	import org.apache.ibatis.session.SqlSession;
	import org.junit.Test;

	import juedaiyuer.entity.User;
	import juedaiyuer.mapping.UserMapperI;
	import juedaiyuer.util.MyBatisUtil;

	/**
	 * @author juedaiyuer
	 * 
	 * 1. Mybatis基于注解实现CURD单元测试
	 * 
	 * */

	public class TestCURDAnnotationMapper {
	
		@Test
		public void testAdd()
		{
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			UserMapperI mapper = sqlSession.getMapper(UserMapperI.class);
		
			User user = new User();
			user.setName("秋意寒");
			user.setAge(21);
		
			int add = mapper.add(user);
		
			sqlSession.close();
			System.out.println(add);
		}
	
		@Test
		public void testDelete()
		{
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			UserMapperI mapper = sqlSession.getMapper(UserMapperI.class);
		
			int retResult = mapper.deleteById(6);
		
			sqlSession.close();
			System.out.println(retResult);
		}
	
		@Test
		public void testGetAll()
		{
			SqlSession sqlSession = MyBatisUtil.getSqlSession(true);
			UserMapperI mapper = sqlSession.getMapper(UserMapperI.class);
		
			List<User> userList = mapper.getAll();
		
			sqlSession.close();
			System.out.println(userList);
		}
	
	}


---
##BUG追思##

**initializationError**

单元测试时,忘记写@Test  


	Cause: org.apache.ibatis.builder.BuilderException: Error creating document instance.  Cause: org.xml.sax.SAXParseException: The processing instruction target matching "[xX][mM][lL]" is not allowed.

在xml中文件首部不能有任何东西(包括空格,换行)  




---

#source#

1. [孤傲苍狼Mybatis笔记](http://www.cnblogs.com/xdp-gacl/p/4261895.html)

