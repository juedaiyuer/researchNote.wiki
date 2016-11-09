##hashMap笔记##

![hashmap](https://github.com/juedaiyuer/my_images/blob/master/java/collection/hashmap.jpg)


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

**hashmap随机存取**

	//存储时:
	int hash = key.hashCode();// 这个hashCode方法这里不详述,只要理解每个key的hash是一个固定的int值
	int index = hash % Entry[].length;
	Entry[index] = value;

	//取值时:
	int hash = key.hashCode();
	int index = hash % Entry[].length;
	return Entry[index];


##源码分析##

*put(K key,V value)源码*

    public V put(K key, V value) 
    { 
     // 如果 key 为 null，调用 putForNullKey 方法进行处理
     if (key == null) 
         return putForNullKey(value);   
     // 根据 key 的 keyCode 计算 Hash 值
     int hash = hash(key.hashCode()); 
     // 搜索指定 hash 值在对应 table 中的索引 
     int i = indexFor(hash, table.length);
     // 如果 i 索引处的 Entry 不为 null，通过循环不断遍历 e 元素的下一个元素 
     for (Entry<K,V> e = table[i]; e != null; e = e.next) 
     { 
         Object k;   
         //找到指定 key 与需要放入的 key 相等（hash 值相同,通过 equals 比较放回 true）  
         if (e.hash == hash && ((k = e.key) == key || key.equals(k)))   
         {   
             V oldValue = e.value;   
             e.value = value;   
             e.recordAccess(this);   
             return oldValue;   
         }   
     } 
     // 如果 i 索引处的 Entry 为 null，表明此处还没有 Entry 
     modCount++; 
     // 将 key、value 添加到 i 索引处
     addEntry(hash, key, value, i); 
     return null; 
    } 



- 优雅设计:新添加的Entry对象放入table数组bucketIndex索引处,而最早放入该 bucket 中的 Entry 则位于这个 Entry 链的最末端
- 添加位置由K-V对的Value决定
- HashMap里面实现一个静态内部类Entry，其重要的属性有 key , value, next，Entry就是HashMap键值对实现的一个基础bean，我们上面说到HashMap的基础就是一个线性数组，这个数组就是Entry[]，Map里面的内容都保存在Entry[]里面。


*addEntry源代码*

    void addEntry(int hash, K key, V value, int bucketIndex) 
    { 
        // 获取指定 bucketIndex 索引处的 Entry   
        Entry<K,V> e = table[bucketIndex];     
        // 将新创建的 Entry 放入 bucketIndex 索引处，并让新的 Entry 指向原来的 Entry   
        table[bucketIndex] = new Entry<K,V>(hash, key, value, e);   
        // 如果 Map 中的 key-value 对的数量超过了极限  
        if (size++ >= threshold)   
            // 把 table 对象的长度扩充到 2 倍。  
            resize(2 * table.length);    
    }








