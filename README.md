![weiyijie24 · Open source](./graph.svg)

### 你好，我是 weiyijie24 👋

我喜欢用几行代码复现一个棘手的 bug，再写个测试，防止它悄悄回来。

I like turning tricky bugs into small, reproducible tests.

#### 开源笔记 · Field notes

**PyGraphistry**　`Python`　`pandas`

两个节点、一条边，为什么折叠时会报线程锁错误？`collapse()` 试图复制整个图对象，包括不能复制的数据库连接。我把复制范围缩小到节点表和边表，保留原来的会话。

[问题复现 · #3255](https://github.com/graphistry/pygraphistry/issues/3255)　/　[修复与测试 · PR #3256](https://github.com/graphistry/pygraphistry/pull/3256)　/　[代码仓库](https://github.com/weiyijie24?tab=repositories)
