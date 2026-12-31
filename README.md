![weiyijie24 · Python / Graphs / Tools](./field.svg)

**你好 👋**　我喜欢用几行代码复现一个棘手的 bug，再写个测试，防止它悄悄回来。<br>
I like turning tricky bugs into small, reproducible tests.

## 这两棵树一样吗？

我在 [NetworkX 的教程提案](https://github.com/networkx/nx-guides/pull/163) 里画了两棵树。它们各有 6 个节点、5 条边，只有橙色叶子接的位置不同。

**只移动节点，不改连线，能让它们完全重合吗？**

![左图从双圈节点伸出的三条分支分别长 1、1、3 条边，右图分别长 1、2、2 条边。](./trees.svg)

<details>
<summary><strong>展开答案</strong>　·　从双圈节点看起</summary>

**不能。** 每棵树里，只有双圈节点连着 3 条边，所以这两个节点必须重合。再数一数它们的三个邻居各连了几条边。

- 左图的邻居度数之和为 **2 + 1 + 1 = 4**。
- 右图的邻居度数之和为 **2 + 2 + 1 = 5**。

移动节点不会改变这个和，所以两棵树不同构。反过来，和相同也不能证明两张图同构。

[原问题 #154](https://github.com/networkx/nx-guides/issues/154)　·　[用 Python 验证](https://github.com/networkx/nx-guides/pull/163/files)

</details>

## 开源贡献 · Open PRs

<a id="graph"></a>

### [PyGraphistry](https://github.com/graphistry/pygraphistry/pull/3256)　已合并 · 线程锁之谜

只有两个节点、一条边，为什么 `collapse()` 会报线程锁错误？它试图复制整个图对象，连数据库连接里的锁也没放过。我的改动只复制要修改的两张表，保留原会话。

> **273 → 42 毫秒**　我在图里另加了一条不相连的长链（8,192 个节点），对比逐次扫描边表和复用有效邻接索引的耗时。这是 Windows 上用 pandas 直接调用 `collapse()` 的本地对照结果，取 7 次热运行的中位数。
>
> [复现问题](https://github.com/graphistry/pygraphistry/issues/3255)　·　[对照数据与测试](https://github.com/graphistry/pygraphistry/pull/3256#issuecomment-8207654775)

### [GoVex](https://github.com/govex-go/govex/pull/497)　已合并 · LSP 多行导入补全

让多行 `from ... use/export` 语句也能完成补全与自动导入，并修复回退扫描和 H001 诊断范围。原问题 [#496](https://github.com/govex-go/govex/issues/496) 已由该 PR 关闭。

<a id="diagram"></a>

### [Drawpyo](https://github.com/XMCesari/drawpyo/pull/187)　从邻接表到流程图

把这张邻接表交给 `GraphDiagram.from_adjacency_list()`，就能生成可编辑的 draw.io 图。`a` 和 `b` 互相连接，`c` 单独保留。

```python
{a: [b], b: [a], c: []}
```

节点沿用原来的样式和位置，需要重新排版时再调用 `auto_layout()`。

[设计需求 #84](https://github.com/XMCesari/drawpyo/issues/84)　·　[实现与测试 #187](https://github.com/XMCesari/drawpyo/pull/187/files)

<a id="shell"></a>

### 工具与文档

- **[Jupyter nbviewer](https://github.com/jupyter/nbviewer/pull/1141)**　让 `feature/x` 里的斜杠留在分支名里，点开笔记本时不会误入 `x` 目录。
- **[Xonsh](https://github.com/xonsh/xonsh/pull/6733)**　用 `pipeline.multi` 一次传回标准输出、标准错误和退出码，让命令别名保留失败时的诊断信息。[原需求](https://github.com/xonsh/xonsh/issues/6683)
- **[python-graphblas](https://github.com/python-graphblas/python-graphblas/pull/782)**　给 API 文档加上可跳转的方法摘要，逐一核对了 92 个链接。

## 实验笔记 · Lab notes

**[CairoSVG](https://github.com/Kozea/CairoSVG/issues/461#issuecomment-8189788001)**　旧版 Inkscape 文件里的文字框为什么变成了黑块？跳过 `flowRoot` 子树后，黑块消失了，281 张回归测试图与原图逐像素一致。已在 issue 分享修复分支，尚未提交 PR。

<a id="viz"></a>

**[Vega-Altair](https://github.com/vega/altair/pull/4356)**　用 `mark_trail()` 画向量场，让线条从粗到细表示方向，省去角度计算。图库已有类似图例，提案已关闭，未合并。[查看示例代码](https://github.com/vega/altair/pull/4356/files)

---

[全部公开 PR](https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests)　·　[代码仓库](https://github.com/weiyijie24?tab=repositories)
