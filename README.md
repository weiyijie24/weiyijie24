![weiyijie24 · Open source](./graph.svg)

### 你好，我是 weiyijie24 👋

我喜欢把难复现的问题缩小到几行代码，再用测试把它留下来。

I like turning tricky bugs into small, reproducible tests.

#### 开源笔记 · Field notes

**[PyGraphistry · #3255](https://github.com/graphistry/pygraphistry/issues/3255)**　`Python`　`pandas`

两个节点、一条边，为什么折叠时会报线程锁错误？`collapse()` 深拷贝了整个图对象，连数据库连接也一起复制了。修复思路是只复制要改写的数据表，让连接留在原来的会话里。

[代码仓库 · Repositories](https://github.com/weiyijie24?tab=repositories)　/　[提交的改动 · Pull requests](https://github.com/pulls?q=is%3Apr+author%3Aweiyijie24)
