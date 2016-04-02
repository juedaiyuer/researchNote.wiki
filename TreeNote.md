#数据结构-树#

- 分层次组织在管理上具有更高的效率
- 静态查找,动态查找

---

**查找方法**

- 哨兵方法

1. 顺序查找算法的时间复杂度O(n)
2. Binary Search,时间复杂度O(logN)

- 有序存放,数组结构
- 由二分查找可以画出二分查找的判定树

*判定树*

- 判定树上每一个节点需要查找次数刚好为该结点所在的层数
- n结点的判定树深度为[logN]+1 (log取2,方括号取整)
- ASL 平均成功查找次数 第几层所在元素的个数*第几层 / 总节点数


*树的表现*

- 儿子-兄弟表示法(儿子指第一个儿子)

##二叉树##

- 完全二叉树(从上往下,从左到右,结点序号与满二叉树相同)；换句话说,满二叉树最后一层右侧节点没有几个的形式

*重要性质*

1. 一个二叉树第i层的最大结点数 2^(i-1)
2. 深度为k的二叉树最大结点总数为:2^k - 1
3. 对于任何非空二叉树T,N(0)表示叶结点的个数,N(1)非叶结点有一个儿子的个数...N(0) = N(2)+1


*常用的遍历方法*

![树](https://github.com/juedaiyuer/my_images/blob/master/Tree.png)

- 先序遍历 根-左子树-右子树

	void PreOrderTraversal(BinTree BT)
	{
		if(BT)
		{
			printf("%d",BT->Data);
			PreOrderTraversal(BT->Left);
			PreOrderTraversal(BT->Right)
		}
	}


- 中序 左子树-根结点-右子树

	void PreOrderTraversal(BinTree BT)
	{
		if(BT)
		{
			PreOrderTraversal(BT->Left);
			printf("%d",BT->Data);		
			PreOrderTraversal(BT->Right)
		}
	}

>(D->B->E->F)->A->(G->H->C->I)


3. 后序 右-根-左
4. 层次遍历 

*存储结构*

1. 顺序存储结构(数组存储方法)
2. 链表存储








