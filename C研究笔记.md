>C语言的回顾，重要目的在于熟悉Linux平台下，C语言的开发  
>掌握其平台下GDB调试

##指针##

>简单的交换函数，能够说明意义

 #include<stdio.h>
    
    void change(int a,int b)
    { 
       int tmp = a;
       a = b;
       b=tmp;
    }

    int main()
    {  
       int a=5;
       int b=3;
       change(a,b);
   
       printf("num a=%d\n num b=%d\n",a,b);
     }

---
    #include<stdio.h>
    
    void change(int *a,int *b)
    { 
       int tmp = *a;
       *a = *b;
       *b=tmp;
    }

    int main()
    {  
       int a=5;
       int b=3;
       change(&a,&b);
   
       printf("num a=%d\n num b=%d\n",a,b);
     }

>其实第一个程序而言，之所以失败的原因，变量的生存周期问题，局部变量仅在函数体内生效；

**gdb**

*生成可调试的程序*

    gcc -g main.c -o main.out 

**gdb**

- l 显示代码；未显示完全，可以再次输入 l,或者回车
- start 单步调试，从main函数开始
- p 打印变量的值
- s 进入函数体，相当于step into ; n只能在一个函数体内部执行{}，单纯的下一步 
- bt 查看堆栈
- f num 跳转
