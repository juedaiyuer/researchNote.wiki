#C++研究笔记#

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



    


  

