#图笔记#

![graph](https://github.com/juedaiyuer/my_images/blob/master/algorithm/graph/graph.png)

顶点表：V0,V1,V2,V3  

临接表：图的存储结构，上图的总体即是临接表  

![edgeSetArray 边集数组](https://github.com/juedaiyuer/my_images/blob/master/algorithm/graph/edgeSetArray.jpeg)



##深层优先遍历##



##拓扑排序##

- 对一个有向无环图(Directed Acyclic Graph简称DAG)G进行拓扑排序，是将G中所有顶点排成一个线性序列，使得图中任意一对顶点u和v，若<u，v> ∈E(G)，则u在线性序列中出现在v之前。
- 通常，这样的线性序列称为满足拓扑次序(Topological Order)的序列，简称拓扑序列。

![TopologicalOrder](https://github.com/juedaiyuer/my_images/blob/master/algorithm/graph/TopologicalOrder.jpg)

该DAG的拓扑序列为A B C D或者A C B D

![TopologicalOrder1](https://github.com/juedaiyuer/my_images/blob/master/algorithm/graph/TopologicalOrder1.jpg)

而此有向图是不存在拓扑序列的，因为图中存在环路


- [拓扑排序](http://www.cnblogs.com/dolphin0520/archive/2011/04/16/2017737.html)



##代码区##

- [自己的代码](https://github.com/juedaiyuer/my_images/tree/master/algorithm/graph)
- [参考代码](https://github.com/hapjin/data-structures-and-abstraction-with-java/tree/master/graph)


##source##

- [数据结构--图 的JAVA实现(上)](http://www.cnblogs.com/hapjin/p/4760934.html)
- [hapjin代码实现（Github）](https://github.com/hapjin/data-structures-and-abstraction-with-java/tree/master/graph)
- [编程面试的10大算法概念汇总](http://blog.jobbole.com/52144/)


>面试博文中写了一个容易实现的图数据结构，未机上测试
