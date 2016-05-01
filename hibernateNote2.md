#hibernate笔记2#

##映射类型##

1. 一对多(one to many)
2. 多对一(many to one)
3. 一对一(one to one)
4. 多对多(many to many)

##一对多关联##

在数据库中,可以通过添加主外键的关联,表现一对多的关系  

##MyEclipse下的开发##

###jar包###

**手动添加jar包**

1. 建立一个lib,将jar包复制到lib下
2. 选择lib目录下的所有jar包
2. 鼠标右键-bulid path

**IDE本身支持**

鼠标右键-MyEclipse-Add Hibernate Capabilities  

或者 project facets(capabilities)  

###Hibernate主配置文件###

**hibernate的解压缩包拷贝**

cfg.xml (config的简写)

	<!DOCTYPE hibernate-configuration PUBLIC
		"-//Hibernate/Hibernate Configuration DTD 3.0//EN"
		"http://www.hibernate.org/dtd/hibernate-configuration-3.0.dtd">

	<hibernate-configuration>
	    <session-factory>
		<property name="hibernate.dialect">org.hibernate.dialect.MySQLDialect</property>
		<property name="hibernate.connection.driver_class">com.mysql.jdbc.Driver</property>
		<property name="hibernate.connection.username">root</property>
		<property name="hibernate.connection.password"></property>
		<property name="hibernate.connection.url">
			<![CDATA[
				jdbc:mysql://localhost:3306/hibernate?useUnicode=true&characterEncoding=utf8
			]]>
		</property>
		<property name="show_sql">true</property>
		<property name="hbm2ddl.auto">update</property>
	    
	    	<!-- 指定映射文件的路径 -->

	    </session-factory>
	</hibernate-configuration>


###创建工具类###

    package util;

    import org.hibernate.Session;
    import org.hibernate.SessionFactory;
    import org.hibernate.boot.registry.StandardServiceRegistry;
    import org.hibernate.boot.registry.StandardServiceRegistryBuilder;
    import org.hibernate.cfg.Configuration;

    public class hibernateUtil {
	    private static SessionFactory sessionFactory;
	    private static Session session;
	
	    static
	    {
		    //创建Configuration对象,读取主配置文件cfg.xml,完成初始化
		    Configuration config = new Configuration().configure();
		    //hibernate 4.x 使用的方法
		    StandardServiceRegistryBuilder ssrb = new StandardServiceRegistryBuilder().applySettings(config.getProperties());
		    StandardServiceRegistry ssr = ssrb.build();
		    sessionFactory= config.buildSessionFactory(ssr);
		
	    }
	    //获取sessionFactory
	    public static SessionFactory getSessionFactory()
	    {
		    return sessionFactory;
	    }
	
	    //获取Session
	    public static Session getSession()
	    {
		    return sessionFactory.openSession();
	    }
	
    //关闭session
	    public static void closeSession(Session session)
	    {
		    if(session!=null)
		    {
			    session.close();
		    }
	    }
	
    }


###mysql数据库中建立表###

**建立一个students.sql文件**

    create table grade
    (
	    gid int primary key,
	    gname varchar(20) not null,
	    gdesc varchar(50)
    );

    create table student
    (
	    sid int primary key,
	    sname varchar(20) not null,
	    sex char(2),
	    gid int
    );

    //外键约束

    alter table student add constraint fk_student_gid foreign key (gid)
    references grade(gid);


###创建持久化类###

>一对多的关系,一个班级对应多名学生

    package entity;

    import java.io.Serializable;

    public class Student implements Serializable {
	    private int sid;
	    private String sname;
	    private String sex;
	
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
	    public String getSex() {
		    return sex;
	    }
	    public void setSex(String sex) {
		    this.sex = sex;
	    }
	
	
    }


    package entity;

    import java.io.Serializable;
    import java.util.HashSet;
    import java.util.Set;

    public class Grade implements Serializable {
	    private int gid;
	    private String gname;
	    private String gdesc;
	
	    //在一方定义一个多方的集合
	    //使用Set集合,不可以重复
	    private Set<Student> students = new HashSet<Student>();

	    public int getGid() {
		    return gid;
	    }

	    public void setGid(int gid) {
		    this.gid = gid;
	    }

	    public String getGname() {
		    return gname;
	    }

	    public void setGname(String gname) {
		    this.gname = gname;
	    }

	    public String getGdesc() {
		    return gdesc;
	    }

	    public void setGdesc(String gdesc) {
		    this.gdesc = gdesc;
	    }

	    public Set<Student> getStudents() {
		    return students;
	    }

	    public void setStudents(Set<Student> students) {
		    this.students = students;
	    }

	    public Grade() {
		
	    }

	    public Grade(int gid, String gname, String gdesc, Set<Student> students) {
		    super();
		    this.gid = gid;
		    this.gname = gname;
		    this.gdesc = gdesc;
		    this.students = students;
	    }
    }


###映射文件的配置###

**说明**


##MyEclipse使用技巧##

>使用IDE提供的支持来简化操作

###添加数据库连接视图###

MyEclipse的右上角-open perspective-MyEclipse Database Explorer  

或者是  

菜单栏-Window-Show View-Other 展开MyEclipse Database 选择DB Browser  

![myeclipse连接数据库视图方法](http://img.blog.csdn.net/20160501172422471)

![myeclipse添加hibernate支持方法](http://img.blog.csdn.net/20160501174927341)

![myeclipse配置文档和获取会话](http://img.blog.csdn.net/20160501175003482)

![myeclipse添加数据库连接](http://img.blog.csdn.net/20160501175011373)

##反向工程##

>根据数据库中的表,自动生成持久化类和映射关系文件

**创建实体包entity**







