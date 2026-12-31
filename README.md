![weiyijie24 · Python / Graphs / Tools](./field.svg)

**你好 👋**　我喜欢用几行代码复现一个棘手的 bug，再写个测试，防止它悄悄回来。<br>
I like turning tricky bugs into small, reproducible tests.

<sub><a href="#user-content-merged">已合并贡献</a> · <a href="#user-content-open">待审提案</a> · <a href="#user-content-lab">实验笔记</a> · <a href="https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests">全部公开 PR</a> · <a href="https://github.com/weiyijie24?tab=repositories">代码仓库</a></sub>

![工程方向：图计算与性能、终端与 UI、SQL 与编译器、类型与工具链](./focus-strip.svg)

## 这两棵树一样吗？

我在 [NetworkX 的教程提案](https://github.com/networkx/nx-guides/pull/163)（待审）里画了两棵树。它们各有 6 个节点、5 条边，只有橙色叶子接的位置不同。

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

<a id="开源贡献--open-prs"></a>
<a id="merged"></a>

## 已合并贡献 · Merged Contributions

| 项目 | 领域 | 核心问题与结果 |
| :--- | :--- | :--- |
| [PyGraphistry #3256](https://github.com/graphistry/pygraphistry/pull/3256) | 图计算 · 性能 | 修复 `collapse()` 拷贝连接锁；8,192 节点本地对照耗时 **273 → 42 毫秒** |
| [Leo Agent #561](https://github.com/shoaibyazdani/leo-agent/pull/561) | 终端 UI · 排版 | 基于 `Intl.Segmenter` 按字素簇与显示列宽折行；Windows 本地 **115/115 通过** |
| [SQLAlchemy-CUBRID #1541](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1541) | 数据库方言 · Alembic | 括号深度扫描忽略引号内字面量；162 项离线回归与 CUBRID 11.4 实库 CI 全绿 |
| [GoVex #497](https://github.com/govex-go/govex/pull/497) | 语言服务 · LSP | 支持多行 `from ... use/export` 补全与自动导入；关闭 [#496](https://github.com/govex-go/govex/issues/496) |

<a id="graph"></a>
<a id="pygraphistry已合并--线程锁之谜"></a>

### [PyGraphistry #3256](https://github.com/graphistry/pygraphistry/pull/3256)　·　已合并　·　线程锁之谜

只有两个节点、一条边，为什么 `collapse()` 会报线程锁错误？它试图复制整个图对象，连数据库连接里的锁也没放过。我的改动只复制要修改的两张表，保留原会话。

![PyGraphistry #3256 本地性能对照：8,192 节点 collapse() 耗时从 273 ms 降至 42 ms，提速约 6.5 倍](./pygraphistry-bench.svg)

> **273 → 42 毫秒**　我在图里另加了一条不相连的长链（8,192 个节点），对比逐次扫描边表和复用有效邻接索引的耗时。这是 Windows 上用 pandas 直接调用 `collapse()` 的本地对照结果，取 7 次热运行的中位数。
>
> [复现问题 #3255](https://github.com/graphistry/pygraphistry/issues/3255)　·　[对照数据与测试](https://github.com/graphistry/pygraphistry/pull/3256#issuecomment-8207654775)

### [Leo Agent #561](https://github.com/shoaibyazdani/leo-agent/pull/561)　·　已合并　·　终端宽字符与字素簇折行

Ink TUI 此前按 Unicode 码点数计算行宽并硬切长 token，导致中日韩宽字符与组合 emoji 撑破列宽、滚动行数与滚动条漂移，硬切还会拆碎字素簇。改动抽离基于 `Intl.Segmenter` 的字素簇与终端单元格宽度计算模块，统一折行与分隔线填充宽度，即使列宽为 1，也能按完整字素继续折行。

> **作者在 Windows 本地运行 ui-tui 测试，115/115 通过**　覆盖宽字符列宽边界、组合标记 / ZWJ / 国旗 / 肤色字素簇完整性、Ink 实际渲染行数一致性与 ASCII 折行兼容。
>
> [原问题 #554](https://github.com/shoaibyazdani/leo-agent/issues/554)　·　[改动与测试 #561](https://github.com/shoaibyazdani/leo-agent/pull/561)

### [SQLAlchemy-CUBRID #1541](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1541)　·　已合并　·　引号感知的索引过滤条件对比

Alembic 对比带过滤条件的索引时，误把单引号字符串字面量里的括号当成表达式括号，导致过滤条件判定不一致。我在 `CubridImpl._normalize_index_sql` 中实现引号感知的括号深度扫描，忽略字符串内括号（含 `''` 转义），并仅在整段表达式首尾配对时剥离外层括号。162 项离线 Alembic 回归与上游 CUBRID 11.4 实库 CI 全绿，合并提交 `46cb95fb`（2026-12-31 23:09 UTC+8）已关闭 [#1532](https://github.com/cubrid-lab/sqlalchemy-cubrid/issues/1532)。

> **162 项离线 Alembic 回归与 CUBRID 11.4 实库 CI 全绿**　覆盖单引号内的 `)` / `(`、双单引号转义、大小写保留与真实分组表达式对比。
>
> [原问题 #1532](https://github.com/cubrid-lab/sqlalchemy-cubrid/issues/1532)　·　[合并提交 46cb95fb](https://github.com/cubrid-lab/sqlalchemy-cubrid/commit/46cb95fb79ce8f1133480df1859bf3f5c50ff101)

<a id="govex已合并--lsp-多行导入补全"></a>

### [GoVex #497](https://github.com/govex-go/govex/pull/497)　·　已合并　·　LSP 多行导入补全

让多行 `from ... use/export` 语句也能完成补全与自动导入，并修复回退扫描和 H001 诊断范围。原问题 [#496](https://github.com/govex-go/govex/issues/496) 已由该 PR 关闭。

<a id="open"></a>

## 待审提案 · Open PRs

<a id="diagram"></a>
<a id="drawpyo从邻接表到流程图"></a>

### [Drawpyo #187](https://github.com/XMCesari/drawpyo/pull/187)　·　待审　·　从邻接表到流程图

把这张邻接表交给 `GraphDiagram.from_adjacency_list()`，就能生成可编辑的 draw.io 图。`a` 和 `b` 互相连接，`c` 单独保留。

```python
{a: [b], b: [a], c: []}
```

节点沿用原来的样式和位置，需要重新排版时再调用 `auto_layout()`。

[设计需求 #84](https://github.com/XMCesari/drawpyo/issues/84)　·　[实现与测试 #187](https://github.com/XMCesari/drawpyo/pull/187/files)

<a id="shell"></a>
<a id="工具与文档"></a>

### 工具、编译与文档

- **[RedCell #1430](https://github.com/martian56/redcell/pull/1430)**　·　待审 — 在 `scripts/sync_provider_catalog.py` 新增 `kept_reason()` 与 `build_with_reasons()`，模型目录同步时对沿用旧列表的 provider 明确打印保留原因（缺席、空列表、全部弃用或无可用模型）。[原问题 #1042](https://github.com/martian56/redcell/issues/1042)
- **[tsoa #1979](https://github.com/lukeautry/tsoa/pull/1979)**　·　待审 — 在 `TypeResolver.resolveWrittenUnion` 复用 `isRefType`，消除 `Entity | Promise<Entity>` 联合类型在元数据、路由校验模型与 Swagger 2.0 中的重复引用。[原问题 #775](https://github.com/lukeautry/tsoa/issues/775)
- **[sqlalchemy-cubrid #1540](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1540)**　·　待审 — 按数据库列名匹配 `MERGE` 插入简写。
- **[Jupyter nbviewer #1141](https://github.com/jupyter/nbviewer/pull/1141)**　·　待审 — 让 `feature/x` 里的斜杠留在分支名里，点开笔记本时不会误入 `x` 目录。
- **[Xonsh #6733](https://github.com/xonsh/xonsh/pull/6733)**　·　待审 — 用 `pipeline.multi` 一次传回标准输出、标准错误和退出码，让命令别名保留失败时的诊断信息。[原需求 #6683](https://github.com/xonsh/xonsh/issues/6683)
- **[python-graphblas #782](https://github.com/python-graphblas/python-graphblas/pull/782)**　·　待审 — 给 API 文档加上可跳转的方法摘要，逐一核对了 92 个链接。

<a id="lab"></a>

## 实验笔记 · Lab Notes

- **[CairoSVG #461](https://github.com/Kozea/CairoSVG/issues/461#issuecomment-8189788001)**　·　实验记录 — 旧版 Inkscape 文件里的文字框为什么变成了黑块？跳过 `flowRoot` 子树后，黑块消失了，281 张回归测试图与原图逐像素一致。已在 issue 分享修复分支，尚未提交 PR。

<a id="viz"></a>

- **[Vega-Altair #4356](https://github.com/vega/altair/pull/4356)**　·　已关闭（未合并） — 用 `mark_trail()` 画向量场，让线条从粗到细表示方向，省去角度计算。图库已有类似图例，提案已关闭，未合并。[查看示例代码](https://github.com/vega/altair/pull/4356/files)

---

[全部公开 PR](https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests)　·　[代码仓库](https://github.com/weiyijie24?tab=repositories)
