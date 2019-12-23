## 定义
   队尾插入，队首删除，但最大值总是为与队首，故出队时不是按先进先出，而是从大到小。
   优先级队列可以用向量（vector）和双向队列（deque）来实现（注：list container不能用来实现queue，因为list的迭代器不是任意存取iterator，而pop中用到的堆排序时是要求任意存取iterator的）

**priority_queue<vector<int>,less<int> >pq1; //使用递增less<int>函数对象排序**

**priority_queue<deque<int>,greater<int> >pq2; //使用递减greater<int>函数对象排序**

## priority_queue
##### 基本操作：
empty()       pop()      push()     size()     top()
##### 声明方式：
priority_queue<int> q; //从大到小出队

priority_queue<int,vector<int>,greater<int> >q; //从小到大出队
##### 自定义优先级：
struct cmp
{
    operator bool()(int x,int y)
    {
        return x>y;
    }
};
priority_queue<int,vector<int>,cmp>q;
##### 结构体声明方式：
struct node
{
    int x,y;
    friend bool operator<(node a,node b)
    {
        return a.x>b.x;
    }
}
priority_queue<node>q;

//重载'<'时最好不要重载'>',可能会发生编译错误