##Hashmap研究##

>Java HashMap工作原理及实现(evernote)

	public class hashmap {

		public static void main(String[] args) {
			HashMap<String, Integer> map = new HashMap<String, Integer>();

			map.put("语文", 1);

			map.put("数学", 2);

			map.put("英语", 3);

			map.put("历史", 4);

			map.put("政治", 5);

			map.put("地理", 6);

			map.put("生物", 7);

			map.put("化学", 8);

			//增强的for循环；entrySet实现了Set接口,里面存放了键值对k-v

			for(Entry<String, Integer> entry : map.entrySet()) {

			    System.out.println(entry.getKey() + ": " + entry.getValue());

			}

		}

	}

- HashMap参数,容量Capacity；负载因子 Load factor

---

**哈希表**

![哈希表](https://github.com/juedaiyuer/my_images/blob/master/hash.png)

*哈希表是如何确定自己存储到哪一个数组节点中*

- key%len  
- 采用Hash算法决定集合元素的存储位置

>首先HashMap里面实现一个静态内部类Entry，其重要的属性有 key , value, next，从属性key,value我们就能很明显的看出来Entry就是HashMap键值对实现的一个基础bean，我们上面说到HashMap的基础就是一个线性数组，这个数组就是Entry[]，Map里面的内容都保存在Entry[]里面。


**hashmap随机存取**

	//存储时:
	int hash = key.hashCode();// 这个hashCode方法这里不详述,只要理解每个key的hash是一个固定的int值
	int index = hash % Entry[].length;
	Entry[index] = value;

	//取值时:
	int hash = key.hashCode();
	int index = hash % Entry[].length;
	return Entry[index];

