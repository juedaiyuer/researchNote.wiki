#sping笔记---Bean装配#

**承载**
[spring笔记](https://github.com/juedaiyuer/C_Research_note/wiki/springNote)


##bean配置项##

1. id
2. class
3. scope
4. constructor arguments
5. properties
6. autowiring mode
7. lazy-initialization mode
8. initialization/destruction mode

**bean的作用域**

1. singleton 单例,指一个bean容器中只存在一份
2. prototype 每次请求创建新的实例
3. request 每次http请求创建一个实例且仅在当前request有效
4. session 当前session有效
5. global session 基于portlet的web中有效,如果是在web中,同session


