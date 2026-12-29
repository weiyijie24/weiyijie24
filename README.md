![weiyijie24 · Open source](./graph.svg)

### 你好，我是 weiyijie24 👋

我喜欢用几行代码复现一个棘手的 bug，再写个测试，防止它悄悄回来。

I like turning tricky bugs into small, reproducible tests.

## 开源贡献 · Selected contributions

[图计算](#graph)　·　[图表生成](#diagram)　·　[命令行](#shell)　·　[数据可视化](#viz)

<a id="graph"></a>
#### 01　PyGraphistry　`Python`　`pandas`

**两个节点、一条边，折叠时为什么会报线程锁错误？**

`collapse()` 深拷贝了整个图对象，连数据库连接也一起复制。我把复制范围缩小到需要修改的节点表和边表，让新图沿用原来的会话。

[问题 #3255](https://github.com/graphistry/pygraphistry/issues/3255)　↗ [修复与回归测试 · PR #3256](https://github.com/graphistry/pygraphistry/pull/3256)

<a id="diagram"></a>
#### 02　Drawpyo　`Python`　`draw.io`

**从邻接表生成可编辑的流程图。**

`GraphDiagram.from_adjacency_list()` 保留已有节点的样式和位置。遇到环、孤立节点或只作为终点出现的节点，也能生成图。需要重新排版时再调用 `auto_layout()`。

[需求 #84](https://github.com/XMCesari/drawpyo/issues/84)　↗ [图布局与连线 · PR #187](https://github.com/XMCesari/drawpyo/pull/187)

<a id="shell"></a>
#### 03　Xonsh　`Shell`　`Python`

**让命令别名原样返回执行结果。**

用 `pipeline.multi` 一次取回标准输出、标准错误和退出码。这样，别名在转发失败结果时也能保留诊断信息。

[需求 #6683](https://github.com/xonsh/xonsh/issues/6683)　↗ [管道接口与测试 · PR #6733](https://github.com/xonsh/xonsh/pull/6733)

<a id="viz"></a>
#### 04　Vega-Altair　`Vega-Lite`　`pandas`

**不用计算角度，怎样画出旋转的向量场？**

每个向量只用起点和终点两行数据。`mark_trail()` 让线条从粗到细表示方向，长度和颜色表示速度。两种 Altair 写法生成相同的图表，6 项图库测试通过。

[示例需求 #2995](https://github.com/vega/altair/issues/2995)　↗ [向量场示例 · PR #4356](https://github.com/vega/altair/pull/4356)

---

[查看全部公开 PR](https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests)　·　[浏览代码仓库](https://github.com/weiyijie24?tab=repositories)
