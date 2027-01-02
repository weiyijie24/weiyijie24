<a id="top"></a>

![weiyijie24 · Python / TypeScript / Go](./field.svg)

**你好 👋**　我喜欢用几行代码复现一个棘手的 bug，再写个测试，防止它悄悄回来。<br>
I like turning tricky bugs into small, reproducible tests.

<sub><a href="#user-content-merged">已合并 (11)</a> · <a href="#user-content-highlights">代表案例</a> · <a href="#user-content-coauthored">共同署名 (1)</a> · <a href="#user-content-open">待审精选</a> · <a href="#user-content-lab">实验与归档</a> · <a href="https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests">全部公开 PR</a> · <a href="https://github.com/weiyijie24?tab=repositories">代码仓库</a></sub>

![贡献概览：11 个直接合并 PR、9 个上游开源项目、1 个共同署名合入、3 个主攻技术栈](./metrics-strip.svg)

![工程方向：Schema 与工具链 (5)、SQL 与编译器 (3)、图计算与几何 (2)、终端与交互 (1)](./focus-strip.svg)

<a id="开源贡献--open-prs"></a>
<a id="merged"></a>

## 已合并贡献 · Merged (11)

以下 11 个 PR 由我直接提交，均已获上游合并（按 4 个工程方向分组：`5 + 3 + 2 + 1 = 11`）。

### Schema 与工具链 (5)

- **[pngjs #417](https://github.com/pngjs/pngjs/pull/417)** — 每次 `PackerAsync.prototype.pack()` 创建独立 `deflate` 流并在发出 PNG 签名前捕获初始化异常，避免重复打包输出 33 字节损坏文件或未捕获异常崩溃（修复 [#252](https://github.com/pngjs/pngjs/issues/252)） · [`3153d921`](https://github.com/pngjs/pngjs/commit/3153d921c1335ab3924838d797c00ba3f9cb4644)

- **[json-schema-faker #923](https://github.com/json-schema-faker/json-schema-faker/pull/923)** — 为 `propertyNames` 前缀正则在重复键时按严格白名单补齐键名，满足 `minProperties`（关闭 [#922](https://github.com/json-schema-faker/json-schema-faker/issues/922)）；100 种子同步/异步 **0/100 → 100/100** · [`f3197070`](https://github.com/json-schema-faker/json-schema-faker/commit/f319707048d4e6d31159045741b8660a2252a5ad)
- **[json-schema-faker #920](https://github.com/json-schema-faker/json-schema-faker/pull/920)** — 组合 schema 合并时保留 `propertyNames` 约束，避免生成非法键名。原 [#897](https://github.com/json-schema-faker/json-schema-faker/issues/897) 示例 **0/60 → 60/60** · [`d3b301a2`](https://github.com/json-schema-faker/json-schema-faker/commit/d3b301a2)
- **[dependency-watchdog #162](https://github.com/martinfrancois/dependency-watchdog/pull/162)** — 清理排除列表时按完整包名边界匹配注释，不再误删 `foo@1.2.30` 等保留项的说明。`src/prune.test.ts` 35/35 · [`fb87886c`](https://github.com/martinfrancois/dependency-watchdog/commit/fb87886c)
- **[RedCell #1430](https://github.com/martian56/redcell/pull/1430)** — 模型目录同步沿用旧列表时输出具体保留原因，便于排查回退。本地目录测试 35/36 通过 · [`4c710eec`](https://github.com/martian56/redcell/commit/4c710eec)

### SQL 与编译器 (3)

- **[SQLAlchemy-CUBRID #1540](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1540)** — `MERGE` 插入简写改按物理列名匹配，避免 Python `key` 不同时报错或误写。44 项 merge + 738 项离线回归 · [`4349a1ab`](https://github.com/cubrid-lab/sqlalchemy-cubrid/commit/4349a1ab)
- **[SQLAlchemy-CUBRID #1541](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1541)** — 索引过滤条件对比忽略单引号字面量内括号，减少 Alembic 误报差异。162 项离线回归 + 实库 CI · [`46cb95fb`](https://github.com/cubrid-lab/sqlalchemy-cubrid/commit/46cb95fb)
- **[GoVex #497](https://github.com/govex-go/govex/pull/497)** — 支持多行 `from ... use/export` 语句补全与自动导入。关闭 [#496](https://github.com/govex-go/govex/issues/496) · [`9ec090bd`](https://github.com/govex-go/govex/commit/9ec090bd)

### 图计算与几何 (2)

- **[PyGraphistry #3256](https://github.com/graphistry/pygraphistry/pull/3256)** — 修复 `collapse()` 复制连接锁报错，改为只复制待改两张表并复用邻接索引。8,192 节点 **273 → 42 ms** · [`b5ca1a08`](https://github.com/graphistry/pygraphistry/commit/b5ca1a08)
- **[flatten-js #369](https://github.com/alexbol99/flatten-js/pull/369)** — `ray_shoot()` 将按坐标容差与边端点 `equalTo()` 的点判为边界，修复顶点附近线段被误判为外部（关闭 [#368](https://github.com/alexbol99/flatten-js/issues/368)）；2027-01-01 合入 `master` · [`8e17bf16`](https://github.com/alexbol99/flatten-js/commit/8e17bf16d425180f3f4900e8c4dab370f32fad79)

### 终端与交互 (1)

- **[Leo Agent #561](https://github.com/shoaibyazdani/leo-agent/pull/561)** — 改按字素簇与终端显示列宽折行，修复中日韩字符和 emoji 撑破布局。Windows `ui-tui` 115/115 · [`1c2fdd88`](https://github.com/shoaibyazdani/leo-agent/commit/1c2fdd88)

<a id="highlights"></a>
<a id="graph"></a>
<a id="pygraphistry已合并--线程锁之谜"></a>

### 代表案例 · Highlights

**PyGraphistry #3256　·　线程锁与 `collapse()` 性能**

两节点一边的最小图在 `collapse()` 中报线程锁错误，原因是它复制了整张图对象（含数据库连接锁）。改动只复制待修改的两张表并保留原会话，同时在有效邻接索引场景下复用索引。

![PyGraphistry #3256 本地性能对照：8,192 节点 collapse() 耗时从 273 ms 降至 42 ms，提速约 6.5 倍](./pygraphistry-bench.svg)

<sub>Windows · pandas 直接调用 · 7 次热运行中位数　|　[原问题 #3255](https://github.com/graphistry/pygraphistry/issues/3255) · [对照数据](https://github.com/graphistry/pygraphistry/pull/3256#issuecomment-8207654775) · [PR #3256](https://github.com/graphistry/pygraphistry/pull/3256)</sub>

**json-schema-faker #920 & #923　·　`propertyNames` 约束保留与重复键补齐**

![json-schema-faker #920 与 #923 AJV 2020-12 校验对照：#920 组合 schema 保留从 0/60 升至 60/60，#923 前缀正则重复键补齐从 0/100 升至 100/100](./schema-results.svg)

- **#920 组合 schema 保留**：`mergePairInto()` 合并组合 schema 时会静默丢弃 `propertyNames`，导致通过 `allOf`、`$ref` 兄弟节点或嵌套 `properties` 合并约束时生成非法键名。改动按合取语义保留 `propertyNames`（不修改输入对象）。原 [#897](https://github.com/json-schema-faker/json-schema-faker/issues/897) 示例在 30 个种子 × 同步/异步 AJV 2020-12 校验下从 **0/60** 升至 **60/60**，11 个新增回归与 823 项测试通过（仅覆盖合并保留部分，不代表整个 `#897` 已解决）。
  <sub>[部分关联 #897](https://github.com/json-schema-faker/json-schema-faker/issues/897) · [PR #920](https://github.com/json-schema-faker/json-schema-faker/pull/920) · [合并提交 `d3b301a2`](https://github.com/json-schema-faker/json-schema-faker/commit/d3b301a2)</sub>

- **#923 前缀正则重复键补齐**：`src/generators/object.ts` 抽离 `padTakenKey()`，新增严格白名单 `collectPaddableConstraints()`（仅允许 `type`、`pattern`、`minLength`、`maxLength`、`allOf`）：当 `propertyNames` 含前缀正则（如 `^x-`、`^foo`）且与 `minProperties >= 2` 冲突时为重复键补齐字符，含未知关键字（如 `not`/`oneOf`/`anyOf`/`$ref`/`enum`/`const`）时保持原有重试路径不绕过约束。PR 描述与实测报告 `^x-`、`^foo` 等用例在 100 种子同步/异步 AJV 2020-12 校验下从 100/100 报错变为 100/100 通过；829 项全量测试、`typecheck`、构建、`dist` 冒烟及上游 CI（`test`、`codecov/patch`、`codecov/project`）全通过。
  <sub>[关闭 #922](https://github.com/json-schema-faker/json-schema-faker/issues/922) · [PR #923](https://github.com/json-schema-faker/json-schema-faker/pull/923) · [合并提交 `f3197070`](https://github.com/json-schema-faker/json-schema-faker/commit/f319707048d4e6d31159045741b8660a2252a5ad)</sub>

<details>
<summary><strong>展开其余 8 个已合并 PR 的技术细节</strong></summary>

- **pngjs #417　·　`PackerAsync` 独立 `deflate` 流与初始化异常捕获**
  每次 `PackerAsync.prototype.pack()` 创建独立 `deflate` 流并在发出 PNG 签名前捕获初始化异常，避免重复打包输出 33 字节损坏文件或因未捕获异常崩溃。[原问题 #252](https://github.com/pngjs/pngjs/issues/252) · [PR #417](https://github.com/pngjs/pngjs/pull/417) · [`3153d921`](https://github.com/pngjs/pngjs/commit/3153d921c1335ab3924838d797c00ba3f9cb4644)

- **flatten-js #369　·　顶点附近点的边界判定**
  `ray_shoot()` 除形状距离判定外，也检查点是否按 `Point.equalTo()` 等于候选边端点；这与逐坐标容差一致，避免顶点容差方框角落因欧氏距离略大于容差而漏判边界。回归覆盖方框四角、坐标越界、线段关系/包含和圆弧端点；PR 描述报告 940 项测试通过、构建成功。[原问题 #368](https://github.com/alexbol99/flatten-js/issues/368) · [PR #369](https://github.com/alexbol99/flatten-js/pull/369) · [`8e17bf16`](https://github.com/alexbol99/flatten-js/commit/8e17bf16d425180f3f4900e8c4dab370f32fad79)

- **dependency-watchdog #162　·　注释按完整包名边界匹配**
  `src/prune.ts` 的 `removeEntries` 此前用 `l.includes(entry)` 判断行内注释，清理 `foo@1.2.3` 时会误删 `foo@1.2.30`、`foo@1.2.3-rc.1`、`other-foo@1.2.3` 和 `@scope/foo@1.2.3` 的说明。改动复用现有 `wholeName()` 做边界匹配，并补充回归测试。本地 Node v24.15.0 下 `src/prune.test.ts` 35/35、`typecheck` 与 6 项入口冒烟通过（Windows 全套存在与未改基线相同的 22 项 POSIX 环境失败）；合入提交 CI `test`、`check`、`remind`、`mirror` 均通过。[关闭 #109](https://github.com/martinfrancois/dependency-watchdog/issues/109) · [PR #162](https://github.com/martinfrancois/dependency-watchdog/pull/162) · [`fb87886c`](https://github.com/martinfrancois/dependency-watchdog/commit/fb87886c)

- **SQLAlchemy-CUBRID #1540　·　`MERGE` 插入简写按物理列名匹配**
  `_resolve_target_column` 在 `by_name=True` 时按物理列名 `col.name` 匹配，避免 Python `key` 不同或冲突时报错/误写；保留映射与元组语义。本地 44 项 merge 与 738 项离线测试、`ruff`、`mypy`、`bandit` 通过。[关闭 #1531](https://github.com/cubrid-lab/sqlalchemy-cubrid/issues/1531) · [PR #1540](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1540) · [`4349a1ab`](https://github.com/cubrid-lab/sqlalchemy-cubrid/commit/4349a1ab)

- **SQLAlchemy-CUBRID #1541　·　Alembic 索引过滤条件对比**
  `CubridImpl._normalize_index_sql` 增加引号感知的括号深度扫描，忽略字符串内括号（含 `''` 转义），仅剥离整段首尾配对的外层括号。162 项离线 Alembic 回归与 CUBRID 11.4 实库 CI 全绿。[关闭 #1532](https://github.com/cubrid-lab/sqlalchemy-cubrid/issues/1532) · [PR #1541](https://github.com/cubrid-lab/sqlalchemy-cubrid/pull/1541) · [`46cb95fb`](https://github.com/cubrid-lab/sqlalchemy-cubrid/commit/46cb95fb)

- **RedCell #1430　·　目录同步回退可观测性**
  在 `scripts/sync_provider_catalog.py` 新增 `kept_reason()` 与 `build_with_reasons()`（保持 `build()` 签名不变），对沿用旧列表的 provider 明确报告原因（缺席、空列表、全部弃用、无可用模型）。Windows Python 3.12 本地目录测试 35/36 通过（`test_seed_uses_the_synced_lists` 因缺少 MSVC Build Tools 未运行），`ruff` 通过。[原问题 #1042](https://github.com/martian56/redcell/issues/1042) · [PR #1430](https://github.com/martian56/redcell/pull/1430) · [`4c710eec`](https://github.com/martian56/redcell/commit/4c710eec)

- **Leo Agent #561　·　终端宽字符与字素簇折行**
  此前按 Unicode 码点计宽并硬切长 token，导致中日韩字符与组合 emoji 撑破列宽、滚动条漂移。改动抽离基于 `Intl.Segmenter` 的字素簇与显示列宽计算模块，统一折行与分隔线填充。Windows 本地 `ui-tui` 测试 115/115 通过。[原问题 #554](https://github.com/shoaibyazdani/leo-agent/issues/554) · [PR #561](https://github.com/shoaibyazdani/leo-agent/pull/561) · [`1c2fdd88`](https://github.com/shoaibyazdani/leo-agent/commit/1c2fdd88)

<a id="govex已合并--lsp-多行导入补全"></a>

- **GoVex #497　·　LSP 多行导入补全**
  支持多行 `from ... use/export` 语句补全与自动导入，修复回退扫描及 H001 诊断范围。[原问题 #496](https://github.com/govex-go/govex/issues/496) · [PR #497](https://github.com/govex-go/govex/pull/497) · [`9ec090bd`](https://github.com/govex-go/govex/commit/9ec090bd)

</details>

<a id="coauthored"></a>

## 共同署名合入 · Maintainer-Adapted (1)

- **[mtth/avsc #541](https://github.com/mtth/avsc/pull/541) → [#548](https://github.com/mtth/avsc/pull/548)**（关闭 [#448](https://github.com/mtth/avsc/issues/448)）— 原提案 `#541` 提出在 `BlockDecoder` 未读完头部即遇 EOF 时抛出 header 错误；因仓库重构，维护者关闭 `#541` 并适配至 `#548` 合入（[`cb29b774`](https://github.com/mtth/avsc/commit/cb29b774)），提交含 `Co-authored-by: weiyijie24`。**未计入上方 11 个本人直接合入 PR。**

<a id="open"></a>

## 待审精选 · Selected Open PRs

以下提案均处于 **open 待审/待合入** 状态，尚未合并；完整列表见[全部公开 PR](https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests)。

- **[node-signpdf #348](https://github.com/vbuch/node-signpdf/pull/348)** · 已获维护者 Approved（待合入） — 修复 `placeholder-plain` 保留并更新 PDF trailer `/ID`，覆盖 `/Prev` 链回溯与边界解析；15/15 检查（含 100% 覆盖率）通过。[原问题 #269](https://github.com/vbuch/node-signpdf/issues/269)
- **[express-openapi-validator #1343](https://github.com/cdimascio/express-openapi-validator/pull/1343)** · 待复审 — 区分 server variable 的 `default` 与 `enum` 校验语义，完成两轮维护者评审修复；4/4 检查通过。[原问题 #889](https://github.com/cdimascio/express-openapi-validator/issues/889)
- **[rule-engine #147](https://github.com/zeroSteiner/rule-engine/pull/147)** · 待复审 — 处理无 UTC 偏移 `datetime` 在属性访问、比较与容器查找中的溢出问题，已完成两轮维护者评审修复。[原问题 #146](https://github.com/zeroSteiner/rule-engine/issues/146)
- **[Harper #5797](https://github.com/HarperFast/harper/pull/5797)** · 待审 — 修复 `read_log` 在 `order: 'desc'` 下漏读最新匹配项；3,000 条合成日志对照下从 10/10 失败变为 10/10 与全量倒序一致。[原问题 #4092](https://github.com/HarperFast/harper/issues/4092)

### 这两棵树一样吗？（[nx-guides #163](https://github.com/networkx/nx-guides/pull/163) · 待审）

两棵树各有 6 个节点、5 条边，只有橙色叶子位置不同。**只移动节点，不改连线，能让它们完全重合吗？**

![左图从双圈节点伸出的三条分支分别长 1、1、3 条边，右图分别长 1、2、2 条边。](./trees.svg)

<details>
<summary><strong>展开答案</strong>　·　从双圈节点看起</summary>

**不能。** 每棵树里只有双圈节点连着 3 条边，所以必须重合。再数它们三个邻居的度数之和：左图 **2 + 1 + 1 = 4**，右图 **2 + 2 + 1 = 5**。移动节点不改变该和，故两树不同构（反之不成立）。

[原问题 #154](https://github.com/networkx/nx-guides/issues/154) · [Python 验证](https://github.com/networkx/nx-guides/pull/163/files)

</details>

<a id="diagram"></a>
<a id="drawpyo从邻接表到流程图"></a>
<a id="shell"></a>
<a id="工具与文档"></a>

- **[Drawpyo #187](https://github.com/XMCesari/drawpyo/pull/187)** — 新增 `GraphDiagram.from_adjacency_list()`，由 `{a: [b], b: [a], c: []}` 生成可编辑 draw.io 图，保留原样式并支持 `auto_layout()`。[需求 #84](https://github.com/XMCesari/drawpyo/issues/84)
- **[tsoa #1979](https://github.com/lukeautry/tsoa/pull/1979)** — 在 `TypeResolver.resolveWrittenUnion` 复用 `isRefType`，消除 `Entity | Promise<Entity>` 在元数据与 Swagger 2.0 中的重复引用。[问题 #775](https://github.com/lukeautry/tsoa/issues/775)
- **[Jupyter nbviewer #1141](https://github.com/jupyter/nbviewer/pull/1141)** — 保留 `feature/x` 分支名中的斜杠，避免误入 `x` 目录。
- **[Xonsh #6733](https://github.com/xonsh/xonsh/pull/6733)** — 新增 `CommandPipeline.multi` 一次返回标准输出、标准错误和退出码，保留命令别名失败诊断。[需求 #6683](https://github.com/xonsh/xonsh/issues/6683)
- **[python-graphblas #782](https://github.com/python-graphblas/python-graphblas/pull/782)** — 为 API 文档添加可跳转的方法摘要（逐一核对 92 个链接）。

<a id="lab"></a>

## 实验与归档 · Notes

- **[CairoSVG #461](https://github.com/Kozea/CairoSVG/issues/461#issuecomment-8189788001)** · 实验记录 — 跳过旧版 Inkscape `flowRoot` 子树消除黑块，281 张回归测试图与原图逐像素一致；已在 issue 分享分支，尚未提交 PR。

<a id="viz"></a>

- **[Vega-Altair #4356](https://github.com/vega/altair/pull/4356)** · 已关闭（未合并） — 用 `mark_trail()` 画向量场示例；图库已有类似图例，提案已关闭未合并。

---

[全部公开 PR](https://github.com/search?q=author%3Aweiyijie24+is%3Apr+is%3Apublic&type=pullrequests)　·　[代码仓库](https://github.com/weiyijie24?tab=repositories)　·　[回到顶部](#user-content-top)
