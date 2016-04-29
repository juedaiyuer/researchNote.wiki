#Hibernate笔记#

ORM 对象/关系映射  

**实际项目中写SQL语句不好吗?**

1. 不同的数据库使用SQL语法不同,比如PL/SQL与T/SQL
2. 同样的功能在不同的数据库中有不同的实现方式.比如分页SQL
3. 程序过分依赖SQL对程序的移植及扩展,维护等带来很大的麻烦

**使用ORM框架技术**

1. Hibernate是java领域的一款开源的ORM框架技术
2. Hibernate对JDBC进行了非常轻量级的对象封装

![hibernate图库](http://img.blog.csdn.net/20160428182927156)

**其它主流的ORM框架技术**

1. MyBatis 前身iBatis
2. Toplink 
3. EJB 本身是JAVAEE的规范


**插件Hibernate Tools**

JBoss推出,简化ORM框架Hibernate,以及JBOSS Seam,EJB3等开发工作


##eclipse下的开发##

**查找安装包**

Help-Install new software-add  

下载到本地,安装...UNTODO

**在线安装**

Find:Jboss-tool  
选择Kepler版本  


##第一个Hibernate程序##

###创建Hibernate的配置文件###

	hibernate.cfg.xml


创建成功后,查看是否出现代码提示功能；如果没有需要手动导入dtd  



    <session-factory>
    <property name="connection.username">root</property>
    <property name="connection.password"></property>
    <property name="connection.driver_class">com.mysql.jdbc.Driver</property>
    <property name="connection.url">jdbc:mysql:///hibernate?useUnicode=true&amp;characterEncoding=UTF-8</property>
    <property name="dialect">org.hibernate.dialect.MySQLDialect</property>
    
    <property name="show_sql">true</property>
    <property name="format_sql">ture</property>
    <property name="hbm2ddl.auto">create</property>
    </session-factory>


###创建持久化类###

**遵循javabean设计原则**

	package hibernateDemo;

	import java.util.Date;

	public class Students {

		private int sid;
		private String sname;
		private String gender;
		private Date birthday;
		private String address;

		public Students() {
		}

		public Students(int sid, String sname, String gender, Date birthday, String address) {

			this.sid = sid;
			this.sname = sname;
			this.gender = gender;
			this.birthday = birthday;
			this.address = address;
		}

		public int getSid() {
			return sid;
		}

		public void setSid(int sid) {
			this.sid = sid;
		}

		public String getSname() {
			return sname;
		}

		public void setSname(String sname) {
			this.sname = sname;
		}

		public String getGender() {
			return gender;
		}

		public void setGender(String gender) {
			this.gender = gender;
		}

		public Date getBirthday() {
			return birthday;
		}

		public void setBirthday(Date birthday) {
			this.birthday = birthday;
		}

		public String getAddress() {
			return address;
		}

		public void setAddress(String address) {
			this.address = address;
		}

		@Override
		public String toString() {
			return "Students [sid=" + sid + ", sname=" + sname + ", gender=" + gender + ", birthday=" + birthday
					+ ", address=" + address + "]";
		}

	}



###创建对象-关系映射文件###

**Hibernate XML Mapping file(hbm.xml)**

创建成功后,在cfg.xml中添加如下代码:  

    <mapping  resource="Students.hbm.xml"/>

###Junit测试###

	@Test 测试方法
	@Before 初始化方法
	@After 释放资源


**创建源程序**

NEW-Source Folder

	package hibernateDemo;

	import java.util.Date;

	import org.hibernate.Session;
	import org.hibernate.SessionFactory;
	import org.hibernate.Transaction;
	import org.hibernate.boot.registry.StandardServiceRegistryBuilder;
	import org.hibernate.cfg.Configuration;
	import org.hibernate.service.ServiceRegistry;
	import org.junit.After;
	import org.junit.Before;
	import org.junit.Test;

	//测试类
	public class StudentsTest {
	
		private SessionFactory sessionFactory;
		private Session session;
		private Transaction transaction;
	
		@Before
		public void init()
		{
			//创建配置对象
			Configuration config = new Configuration().configure();
			//创建服务注册对象
			ServiceRegistry serviceRegistry = new StandardServiceRegistryBuilder().applySettings(config.getProperties()).build();
			//创建会话工厂
			sessionFactory = config.buildSessionFactory(serviceRegistry);
			//会话对象
			session = sessionFactory.openSession();
			//开启事务
			transaction = session.beginTransaction();
		
		}
	
		@After
		public void destroy()
		{
			transaction.commit(); //先提交事务
			session.close();//关闭会话
			sessionFactory.close();
		
		}
	
		@Test
		public void testSaveStudents()
		{
			//生成一个学生对象
		
			Students s = new Students(1,"张三丰","男",new Date(),"武当山");
			session.save(s);
					
		}
		
	}




**导入jar包**

	lib/required Hibernate必备
	
导入Mysql的jdbc驱动  
导入junit4的jar包  


**学会使用用户类库**

方便自己  

window-Preferences-Java-Build Path-User Libraries  

1. junit4
2. hibernate-core
3. mysql-jdbc


**add libraries**

选择上面创建的用户类库  



	



























