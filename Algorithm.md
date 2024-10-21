# 主要算法：
* 树、 图BFS和DFS、 Linked List、Two Points、Binary Search、 Stack
* 其余：UnionFind、DP、Trie

#  二分查找
``` 
不断的缩小区间，直到r=l
lower_bound (>=x) (leftmost/minimum)第一个大于等于X的位置
l, r = 0, n-1
while l < r:
    mid = l+r>>1
    if arr[mid] >= target: r = mid
    else: l = mid+1
return l

upper_bound (>x) (rightmost/maximum) 第一个大于X的位置，而不是X的位置，所以可能答案要l-1
l, r = 0, n (有可能要往回退一个l-1,因此要使得范围到n)
while l < r:
    mid = l+r>>1
    if arr[mid] <= target: l = mid+1
    else: r = mid
return l

二分思想：数据具有**单调性**
（1）问什么猜什么先找mid。确定使用lower_bound还是upper_bound时，以问题中的左半部分为主。
（2）用极值思想确定min/max值，确定l r。
（3）check():符合条件的合法函数

```

# 算法技巧
```
向上除 (a+b-1)/b
求极值时：例如最大绝对值差，往往要求最小值最大值。
快速求数组和：前缀和数组，sm=[0]用1bace
```

# 滑动窗口
```
26个英文字母，可以直接列举。
```

# 时间复杂度
```< 10^8 (5 * 10 ^ 7)
>= 10^8: logn, sqrt(n)
>= 10^7: n
>= 10^5: n, nlogn
>= 10^3: n^2
>= 100: n^3
>= 30: 2^n, binary 

堆技巧：
求最大值时，小顶堆。最小值，大顶堆。
小顶堆：三角形中，顶点永远是最小的。nlog(n)
大顶堆：三角形中，顶点永远是最大的。nlog(n)

setattr(ListNode, "__lt__", lambda a,b:a.val < b.val) 给元素赋值属性,__lt__代表小于的属性,lambda隐匿函数
getattr：从元素中获取某种属性 
hasattr: 判断元素中是否包含某种属性


栈stack：
loop，栈将不符合的值pop，push。

滑动窗口：
loop，反条件while

多路快排：
枚举的值是不变的，第二个for循环时只变化另一个

1 << n 代表 2 的 n 次方

clarify reqs
Test case
Observables
Strategy
Implement
verify

```

# 树(直接想两层就可以root left right来推)
* Search Tree（通常为Binary Search Tree）记模版
* Binary Search Tree:所有的左子树都小于root.val, 所有右子树都大于root.val
* Balanced Tree：平衡树，没有任何节点以及子节点高度差超过1
* Complete Binary Tree：完全二叉树，除了最后一层之外，每一层都完全填满
* Full Binary Tree：满二叉树，相对的是Complete Binary Tree
* 公共祖先：记模版
* Counter计数器： 属于Collections模块，在该模块中还有常见的双端队列Duque和默认字典Defaultdict、有序字典Orderdict、namedtuple具名元组

```
Bottom up(站在root left right)
def dfs(root): 明确dfs定义
    (1)if not root:
        return 0
    (2)l, r = dfs(root.left), dfs(root.right) #站在root处需要的l,r的返回信息
    (3)update 结果值
    (4)与第一步一样，要返回【需要向上面节点传递的结果值】(站在left节点处，看要给root返回什么)
```

```
树层序遍历
(1)q = deque()
(2)q.append(root)
(3)while q:
    k = len(q) (3.1)
    for _ in range(k): (3.2)
        cur = q.popleft()
        if cur.left: q.append(q.left)
        if cur.right: q.append(q.right)

```

```
【重点】中序遍历BST可以得到升序数组（升序的数组可以转为平衡BST，无序的数组转为平衡树）
preorder traversal:
def dfs(root):
    if not root:
        return
    ans.append(root.val) # 决定了前中后
    dfs(root.left)
    dfs(root.right)
ans = []
dfs(root)
return ans
```

```
NodeList

快慢指针：
（1）slow 在后面 fast在前面，fast比slow多走k步，
（2）fast到结尾时，slow的下一个就是要处理的头节点
```
```
DFS: （1）退出条件(可以没有)（2）当前要做什么，走到新的节点要做的事情，比如要把自己标记为0（3）向外走，新的递归
```
```
建图方法：【重点！！所有的图都可以这样建】adjacent-table临接表
edges = [[u1, v1], [u2, v2], [u3, v3], [u4, v4]...]
g = defaultdict(list) # 字典里面的value是数组
for u, v in edges:
    g[u].append(v)
    g[v].append(u) # 此句有没有取决于是否有环
最终要建成的临接表
1:[3，5，2，0]其中1为u,后面的数组中的为v，所以后面的数组是不定长度的。
2:[4，5]

走重复问题：
先判断是否有环：[大部分都可以用已有的数据结构 如colors dict dist 来check是否走重复]
（1）有环：（只要存在一个环就可以,比如从0出发又回到了0）vis 可以用set
（2）无环：dfs(u,p) p表示父节点 u表示当前自己 v表示子节点(如果是单向的，肯定走不回去，就不会重复)
dfs(u, p):# p u v
#exit(可有可无)
更新vis(u)或者g(u) # 分工明确：这一步之操作当前的点
for v in g[u]: #这一步才去向外扩展
    if v!= p:
        dfs(v, u)

dfs(0, -1)

字典定义 d = dict() 或者 d = {} 或者 d = defaultdict() 字典的子集，在python自带的包里面
map定义 mp = map(第一个参数是函数，第二个参数是迭代器)
都是key-value存储，平时用的时候用字典。

```
```
for ni, nj in [(i-1, j), (i+1, j), (i, j-1), (i, j+1)]: #元组列表 ni对应i-1，nj对应j, 要以当前点为原点 这样上面的点为 i,j+1 右上点i+1,j+1
pairwise((-1, 0, 1, 0, -1)) pairwise迭代器 从对象中获取连续重叠对:-1 0, 0 1, 1 0, 0 -1 这些重叠对
             
```
```
BFS 分层：
1.用size len(q)宏观的分层 
2.deque([element1, element2....]) 中只放数组
3.q.append(element1) 
tuple() 不变数组 list[]可变数组
```
```
top sort: indegree ->o-> outdegree 解锁的思想，如果有环就必定无解
1.构造图 key:[v1,v2..] key->v
2.计算indegree 是否能减到0，减到0证明都已解锁
3.把indegree=0的放入queue中
拓扑结构是从外往里缩进解锁，只有把外层的都解决了再往里缩进，像洋葱
```