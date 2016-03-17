#C++研究笔记#

---

**工程化**

    A.h

    成员函数1；
    成员函数2；


    A.c

    #include"A.h"

    A::成员函数1{}
    A::成员函数2{}

    demo.c

    #include"A.h"

    int main()
    {
      todo...
    }

---

**相比于C,C++的新特性**

- C++有布尔类型,C没有哦...  


*初始化方法*

1. 复制初始化 int x = 1024; (C语言有的特性)
2. 直接初始化 int x(1024);


*随用随定义*

1. C语言:所有变量定义必须位于函数体的前面
2. 随用随定义

*输入输出方式*

![C](https://github.com/juedaiyuer/my_images/blob/master/C_IO_2016-03-15%2014:40:01.png)

![C++](https://github.com/juedaiyuer/my_images/blob/master/C%2B%2B_IO_2016-03-15%2014:42:30.png)

- 不用关心占位符 ；譬如 %d ,%f ...
- 不用关心数据类型

    cout << oct|dec|hex|boolalpha << x <<endl; //输出8进制 | 10进制 | 16进制 | 布尔类型

**namespace**

- 给程序分屋子并且取名,解决名字冲突问题
- 调用: 命名::成员


**string类型**

- 包含在头文件<string> ; 命名空间std下

    string name = "rose";
    string name("rose"); 
    string s1(name);
    string s2(n,'c')

    string s = "hello"+"world"; //非法操作?

    getline(cin,name);


##OOP##

**数据的封装**

    class Student
    {
      public:
        void setAge(int _age){age = _age;}
        int getAge(){return age;}
      private:
        string name;
        int age;
    }

- 可以设置只读属性,类的封装不设置对外*写接口*

**内联函数**

- 类内定义的函数优先选择编译为内联函数

![内联函数](https://github.com/juedaiyuer/my_images/blob/master/c_inline.png)  

**类外定义**

1. 同文件 类外定义 类名::成员{}
2. 分文件类外定义  文件名 类名.h  调用者: #include"类名.h"  类名::成员{}

 
##构造函数##

- 构造函数在对象实例化时被自动调用,且仅调用一次  
- 构造函数与类同名  
- 构造函数没有返回值
- 构造函数可以有多个重载形式
- 实例化对象时仅用到一个构造函数  
- 当用户没有定义构造函数时,编译器自动生成一个构造函数  

**初始化列表**

    student():m_strName("rose"),m_iAge(20){}

- 初始化列表先于构造函数执行
- 初始化列表只能用于构造函数  

>侯捷老师提到过推荐使用初始化列表

- 初始化列表可以征服const声明的常量,个人感觉就像先执行初始化列表,进行变量m_Age的初始化,然后const修饰将变量转换成常量
     
    person(int age):m_Age(age){}

    private:
    const int m_Age;


**拷贝构造函数**

*定义*
 
    类名(const 类名 &变量名)

- 没有定义拷贝构造函数,系统会自动生成一个默认的拷贝构造函数
- 直接初始化,复制初始化,系统自动调用拷贝构造函数  

>整个对象的拷贝


##析构函数##
  
    ~类名(){}


**对象数组**

    Coordinage coor[3] //栈实例化对象数组
    coor[0].m_iX  //访问成员

    Coordinate *p = new Coordinate[3];  //堆实例化对象数组
    p[0].m_iX  // p->m_iX 

    p++;

    P->m_iX;   // 第二个单元
    

##深拷贝与浅拷贝##

**浅拷贝**

*两个实例化对象指向同一块内存,最后操作的对象总是覆盖掉前一对象的操作；释放内存时,能够导致内存的二次释放

**深拷贝**

1. 重新申请内存
2. 传入对象的内存赋值给新申请的内存,通常用遍历的方式来赋值

---

'
    Test(const Test& arr){

      m_pArr = new int[m_iCount];
      for(int i=0;i<m_iCount;i++)
      {
        m_pArr[i] = arr.m_pArr[i];
      }
    }

'


