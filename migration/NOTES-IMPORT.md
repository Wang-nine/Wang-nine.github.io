# Notes 导入记录

本次从私人学习仓库导入 3 篇公开知识笔记到 Fuwari。3 篇是 75 篇迁移基线中的 notes 部分，不是笔记数量上限。导入不包含学习档案、练习答案或课堂记录。

## Allowlist（允许导入的源文件）

只读取并导出了以下 3 个文件：

1. `notes/02-math-numpy/01-prediction-and-loss.md`
2. `notes/02-math-numpy/02-bias-and-loss.md`
3. `notes/02-math-numpy/03-stationary-points.md`

明确排除：

- `notes/README.md`：索引含有指向 `learning-state/` 与 `exercises/` 的私人路径。
- `learning-state/` 下的 profile、overview、questions、reviews、sessions。
- `exercises/` 下的全部学生代码与练习产物。
- `curriculum/`、`AGENTS.md`、教师档案、任何课堂对话或提交历史。
- 源仓库中的其它笔记和未列出的文件。

源仓库文件未被修改，本次也没有从源仓库复制整目录。

## 输出文件

| 输出 | Slug | 标题 |
| --- | --- | --- |
| `src/content/posts/llm-learning/math-numpy/01-prediction-and-loss.md` | `llm-math-numpy-01` | 01 前向预测与 MSE：从 batch 输入到标量损失 |
| `src/content/posts/llm-learning/math-numpy/02-bias-and-loss.md` | `llm-math-numpy-02` | 02 bias 与损失：局部变化率与导数入门 |
| `src/content/posts/llm-learning/math-numpy/03-stationary-points.md` | `llm-math-numpy-03` | 03 驻点与局部极值：导数为零说明什么 |

每篇均使用 Fuwari frontmatter：`published`、`description`、`image: ''`、`tags`、`category: "LLM 学习"`、`draft: false`、`lang: zh_CN`、`slug`。标签以 `LLM`、`NumPy`、`数学基础` 为基础，分别补充 `MSE`、`bias` 与 `导数`、`导数` 与 `驻点`。

## 正文处理

- 三篇原文的首个 H1 均被删除，避免与 frontmatter 标题形成双重标题。frontmatter 标题与原文 H1 文本一致。
- 标题以下的章节、说明文字、公式块、表格、代码块与教师归因全部保留。
- 删除的仅是文末私人产物段：练习代码链接与 `learning-state/sessions/` 课堂记录链接。
- 02、03 原文的上一篇相对链接改为规范站内路径 `/posts/llm-math-numpy-01/`、`/posts/llm-math-numpy-02/`。
- 原文中的 M2.1、M2.4、M2.5 等课程内部编号保留，因为它们限定知识范围，不构成掌握声明。
- 原文中的“不是掌握记录，也不是练习答案”“以上展开由教师给出”等教师归因与边界说明保留。

## 日期策略

原文没有可验证的首次发布时间，课堂日期也不等同于公开发布日期。三篇统一使用导入日期 `2026-10-26` 作为 `published`，不写 `updated`，不声称原始课堂时间。每篇文末附注：

> 本文于2026-10-26整理公开，日期为导入日期。

## 隐私与秘密检查

- 已检查三篇正文与 frontmatter：未发现凭证、token、密码、API key、邮箱地址、私有绝对路径、`learning-state` 或 `exercises` 引用。
- 未导入 `notes/README.md` 的私人路径，也未导入任何学生实现。
- 代码块仅为讲解 shape、差商与索引的示例，不是练习解答。
- 未写入用户代码、课堂总结、个人档案或会话记录。

## 链接状态

- 私人链接：已清除，0 个残留。
- 站内交叉链接：使用任务指定的规范路径 `/posts/llm-math-numpy-01/`、`/posts/llm-math-numpy-02/`。
- 外部来源：NumPy 官方文档链接保留。
- 路由：Astro 5 的 collection 使用 `entry.slug`，frontmatter `slug: "llm-math-numpy-0N"` 会生成 `/posts/llm-math-numpy-0N/`。上述规范交叉链接直接生效，不需要额外的路由映射或 schema 改动。

## 后续新增与校验

- 这 3 篇是迁移基线中的 notes 部分，不是永久上限。以后新增普通文章或笔记直接放在 `src/content/posts/`，不需要修改 `migration/legacy-posts.json`；发布校验按 72 条 legacy 与至少 3 篇 notes 的基线检查，并接受新增内容。
- 新增或重写同系列笔记时，必须保留有效且唯一的 frontmatter `slug`（本系列为 `llm-math-numpy-01` 至 `llm-math-numpy-03`）。slug 为空、重复或与 legacy id 冲突会造成分类或路由异常。
- 发布校验与媒体修复工具已合入；媒体修复报告状态为 `applied`，细节见 `migration/media-repair-report.md`。具体行为以实际脚本和测试为准。媒体修复完成不等同于最终浏览器全量 QA 或发布完成。

## 操作边界

仅写入上述 3 篇文章与本记录。未修改源学习仓库，未提交或推送 git，未改动依赖、配置或界面，未触碰 `migration/` 中其它 agent 的文件。

> 以上全文是 2026-10-26 首次导入时的记录，范围仅限当时的 3 篇。下面的 2026-10-28 同步段是后续追加，不回溯修改上面的历史内容。

## 2026-10-28 同步：新增 04、05

### 范围与历史

本节记录第二次 notes 导入，只新增 2 篇。上文的 allowlist、输出清单、日期与操作边界都是 2026-10-26 的历史范围，保持原样不改写；本次范围由本节单独界定。

### Allowlist（本次允许读取的源文件）

1. `notes/02-math-numpy/04-chain-rule.md`
2. `notes/02-math-numpy/05-nonlinear-chain.md`

仍然排除：`notes/README.md`、`learning-state/`、`exercises/`、`curriculum/`、`AGENTS.md`、课堂记录与其它未列出的文件。源仓库文件未修改。

### 输出文件

| 输出 | Slug | 标题 |
| --- | --- | --- |
| `src/content/posts/llm-learning/math-numpy/04-chain-rule.md` | `llm-math-numpy-04` | 04 chain rule：把变化沿链路传回去 |
| `src/content/posts/llm-learning/math-numpy/05-nonlinear-chain.md` | `llm-math-numpy-05` | 05 非线性链：w² 让方向随位置改变 |

### 正文处理

- 删除原文首个 H1，frontmatter 标题与原文 H1 文本一致；删除文末私人产物行（练习代码链接与课堂记录链接）。
- 标题以下的章节、公式块、表格、教师归因与 OpenStax 来源说明逐字保留，不做知识改写。
- 原文中的 M2.4 编号与「掌握证据只在学习档案」「不代表学生已读」等边界说明保留，它们限定知识范围，不构成掌握声明。
- 上一课链接改为规范站内路径：04 指向 `/posts/llm-math-numpy-03/`，05 指向 `/posts/llm-math-numpy-04/`。两条标签文字仍为 03、04 的课程标题。

### 日期策略

沿用首次导入的做法：没有可验证的首次发布时间，统一用导入日期 `2026-10-28`。每篇文末附注：

> 本文于2026-10-28整理公开，日期为导入日期。

### 隐私与链接检查

- 正文与 frontmatter 未发现凭证、token、密码、API key、邮箱、私有绝对路径或 `learning-state` / `exercises` 引用。
- 私人练习链接与 session 标识已删除，站内只保留规范 `/posts/llm-math-numpy-0N/` 交叉链接。
- 外部来源为 OpenStax Calculus Volume 1 §3.6 的公开链接。

### 数量口径

本次之后站内共有 5 篇 notes，配合 72 条 legacy 迁移基线为 77 篇。`75` 只是当时「72 legacy + 3 notes」的迁移基线，不是篇数上限；这里不把 75 当成固定最大值。

### 操作边界（本次）

仅写入上述 2 篇新文章并追加本记录。未修改 01、02、03 三篇既有文章，未改其发布时间，也未改其「正式 chain rule 尚未讲」等原文语境。未触碰学习仓库的档案、练习与课程文件，未改动 legacy 哈希清单、报告、脚本、界面配置或其它文档，未执行 git 操作。

## 2026-10-30 同步：新增 06、07，复核 01–05

### 范围与 Allowlist

本节为第三次 notes 导入的追加记录，不改写前两次历史记录。本次源仓库只读以下 7 个知识笔记文件：

1. `notes/02-math-numpy/01-prediction-and-loss.md`（仅复核）
2. `notes/02-math-numpy/02-bias-and-loss.md`（仅复核）
3. `notes/02-math-numpy/03-stationary-points.md`（仅复核）
4. `notes/02-math-numpy/04-chain-rule.md`（仅复核）
5. `notes/02-math-numpy/05-nonlinear-chain.md`（仅复核）
6. `notes/02-math-numpy/06-batch-mse.md`（新增导入）
7. `notes/02-math-numpy/07-mean-sum.md`（新增导入）

未读取 `notes/README.md`、`learning-state/`、`exercises/`、`curriculum/` 或其它源仓库学习内容，未访问私人链接目标，未修改任何源文件。

### 输出与来源

| 输出 | Slug | 原文标题 |
| --- | --- | --- |
| `src/content/posts/llm-learning/math-numpy/06-batch-mse.md` | `llm-math-numpy-06` | 06 batch MSE：共享参数的贡献汇总 |
| `src/content/posts/llm-learning/math-numpy/07-mean-sum.md` | `llm-math-numpy-07` | 07 mean 与 sum：归约改变的是哪些量 |

新文章正文各自来自同名 allowlist 文件；使用与 04、05 一致的 frontmatter 字段。只删除首个 H1 和文末私人练习、课堂记录内容，将该末行中的上一课链接分别保留为 `/posts/llm-math-numpy-05/`、`/posts/llm-math-numpy-06/`。其余知识正文、公式、代码块、表格、教师归因、来源状态与「不是掌握证明」等边界说明逐字保留，未补写已读来源或独立掌握声明。

### 日期策略

本次本机实际日期核对为 `2026-10-30`，两篇 `published` 均使用该导入日期，不写 `updated`，不把课堂日期当作发布时间。文末统一追加：

> 本文于2026-10-30整理公开，日期为导入日期。

01–05 的原有发布时间与导入附注不变。

### 定向复核与隐私

- 对 01–07 逐篇执行精确转换比对：仅去除源 H1、文末私人产物段并规范上一课链接；博客侧剥离 frontmatter 与导入附注后正文完全一致（统一换行格式后比较，不改写文本）。01–05 公开知识无变化，无需更新既有文章。
- 新增两篇的正文与 frontmatter 定向扫描未发现 `learning-state`、`exercises`、session 标识、私有绝对路径、邮箱或凭证标记；私人练习与课堂记录链接残留 0 个。
- 两篇 Markdown 链接仅为各自上一课的规范站内链接；来源说明原样保留，没有新增外部来源链接或抓取声明。

### 数量与操作边界

本次新增 2 篇，本系列由 5 篇变为 7 篇；按既有 72 条 legacy 基线计算合计为 79 篇，此处不是重新审计 legacy。仅写入两篇新文章并追加本记录，未修改 01–05、脚本、界面、配置或 legacy 基线。未提交或推送 git；全量测试、构建、发布审计及部署交由主任务执行，本节不声称这些检查已通过。

## 2026-10-30 再同步：01–07 工作区格式更新

本节为用户确认「改好了」后的工作区源文同步，不是新增课堂记录，也不将同步日期视为授课日期。上面的历史导入记录保留原样；本节记录其后发生的变化。

### 精确 Allowlist 与输出

仅从 `notes/02-math-numpy/` 读取以下 7 个当前工作区文件，同步至 `src/content/posts/llm-learning/math-numpy/` 下的同名文章：

1. `01-prediction-and-loss.md`
2. `02-bias-and-loss.md`
3. `03-stationary-points.md`
4. `04-chain-rule.md`
5. `05-nonlinear-chain.md`
6. `06-batch-mse.md`
7. `07-mean-sum.md`

允许集合内 7/7 均已读取并同步，没有遗漏；未扩展枚举其它源笔记。未读取私人索引、学习档案、练习文件或课程文件，未跟随私人链接，未读取提交版本替代用户工作区内容。源文件只读。

### 转换与日期

- 正文来自对应工作区源文，删除首个 H1 与文末私人练习、课堂记录内容；保留上一课标签并规范为 `/posts/llm-math-numpy-0N/`。
- 用户明确选择「博客端转换（推荐）」并授权「将博客副本的 latex 代码块转换为 $$ 公式块，公式内容不变，源笔记不动」。因此，仅将显式语言为 `latex` 的 36 个代码围栏改为独立 `$$` display math 分隔符；围栏内原始 TeX 内容（包括缩进与换行）不变，源笔记不动。
- 允许的正文转换仅为删除首个 H1、删除私人尾段、规范上一课链接，以及上述 LaTeX 围栏分隔符转换。其它正文、非 LaTeX 代码与图示围栏、教师归因、来源状态和知识范围边界逐字保留；不静默修订知识或数学。
- 7 篇原 frontmatter 全部保留，不添加 `updated`，不改变标题、slug、分类、标签或发布时间，不因本次同步翻转日期排序。
- 01–03 的 `published` 与导入附注仍为 `2026-10-26`，04–05 仍为 `2026-10-28`，06–07 仍为 `2026-10-30`；本次实际同步日期为 `2026-10-30`。

### 定向验证结果

统一换行后逐篇比较：博客正文剥离 frontmatter 和原始导入附注，与上述限定转换后的源文完全一致，7/7 通过。7 篇正文及 frontmatter 的私人链接、私有绝对路径、邮箱与常见凭证模式扫描均为 0 命中；未输出任何练习实现或课堂记录。

| 文章 | `$` inline math | `$$` block math | 剩余 `latex` 围栏块 | 未改动的其它围栏块 |
| --- | --- | --- | --- | --- |
| 01 | 0 | 4 | 0 | 3 |
| 02 | 0 | 4 | 0 | 3 |
| 03 | 0 | 9 | 0 | 0 |
| 04 | 0 | 7 | 0 | 1 |
| 05 | 0 | 6 | 0 | 1 |
| 06 | 0 | 4 | 0 | 2 |
| 07 | 0 | 2 | 0 | 1 |

最终按包含上述授权分隔符转换的源文规则重新比较，7/7 正文完全一致；36 个公式的 TeX payload 与源文对应围栏内部逐字一致，11 个其它代码/图示围栏未变，剩余 `latex` 代码围栏为 0。使用站点现有 `katex` dependency，对全部 36 个公式直接调用 `katex.renderToString(inner, { displayMode: true, throwOnError: true })`，36/36 通过，无解析错误。私人链接、私有绝对路径、邮箱与常见凭证模式复扫为 0 命中。此检查不是数学正确性证明；完整构建、DOM `.katex-error` 与浏览器溢出检查仍由主任务负责。

### 操作边界

仅写入 7 篇对应文章并追加本记录。未改动排序、动态横幅、配置、脚本或其它并行修改；未提交、推送、SSH 或部署。全量 Node/check/build、KaTeX 浏览器验证与最终部署由主任务负责，本节不声称已完成。

## 2026-11-09 同步：更新 01–07，新增 08 与笔记内代码快照

### 本次授权与精确 Allowlist

用户要求「本地有新笔记了，更新下，注意以前的笔记也有修改加上了代码段，都同步下吧」。本次读取用户明确授权的当前工作区源文，而非以提交版本替代工作区；授权包括这些公开笔记中已经收录的学生代码快照，不包括私人练习目录中的代码文件。此前记录中「未导入学生实现」等陈述仅描述此前批次，不适用于本次明确授权的笔记内快照。

仅只读源仓库 `notes/02-math-numpy/` 下以下 8 个文件，并更新博客 `src/content/posts/llm-learning/math-numpy/` 下的同名文章：

1. `01-prediction-and-loss.md`
2. `02-bias-and-loss.md`
3. `03-stationary-points.md`
4. `04-chain-rule.md`
5. `05-nonlinear-chain.md`
6. `06-batch-mse.md`
7. `07-mean-sum.md`
8. `08-dot-product.md`

未读取私人索引 `notes/README.md`、学习档案、课堂记录、练习文件、课程文件或其它源笔记，未跟随文中的私人链接；未修改源文件。新增 08 标题为「08 点积、内积、外积与叉积」，slug 为 `llm-math-numpy-08`，分类为 `LLM 学习`，上一课指向 `/posts/llm-math-numpy-07/`。

### 转换与隐私边界

- 删除首个 H1；正文知识、表格、示例、来源状态、教师归因、课程范围与「不是独立掌握证明」等说明保留，不补写学习证据。
- 删除私人练习、课堂记录及「原文件」链接共 26 个，保留同一行的上一课导航并规范为 `/posts/llm-math-numpy-0N/`。不在遇到私人链接时截断后续内容，附录标题、快照说明与全部代码块继续保留。
- 按既有私人路径排除边界，仅移除 Python 头部指向私人练习目录的 8 行 `FilePath` 元数据。其它可执行代码、注释、时间戳与作者署名均不改写。公开 GitHub noreply 作者地址保留，共 16 处；本批次不声称「邮箱 0 个」。
- 延续用户此前授权的博客端转换：40 个显式 `latex` 围栏转换为 `$$`（01–07 共 36 个，08 新增 4 个）；TeX payload 包括缩进与换行保持不变。普通 Python / text 围栏与反引号不作格式替换。
- 本次保留 9 个 Python 快照块（01 两个，其余每篇一个）。其中 8 个块仅删除上述路径元数据行，06 的一个块完全不变；14 个其它围栏块（均为 text）payload 完全不变。相较既有博客，01–07 新增 8 个 Python 快照块，新增文章 08 带来 1 个 Python 快照块。

### 日期策略

本机实际导入日期核对为 `2026-11-09`。01–07 原 frontmatter 和原导入附注原样保留，不添加 `updated`，不修改发布时间以提升排序。08 使用 `published: 2026-11-09`、`draft: false`、`lang: zh_CN`、`image: ''`，文末注明「本文于2026-11-09整理公开，日期为导入日期。」这不是授课日期或掌握证明。

### 定向验证与源文件 SHA-256

统一 CRLF / LF 后，逐篇剥离博客 frontmatter 与导入附注，与仅应用上述限定转换的源正文比较，8/8 一致；另行逐块核对 Python（仅准许删除上述路径行）、text 与 TeX payload，全部通过。8 个源文件的字节在操作前后相同。源快照 SHA-256 如下：

| 文件 | SHA-256 | 公式块 | Python 块 | text 块 | 移除 FilePath 行 |
| --- | --- | --- | --- | --- | --- |
| 01-prediction-and-loss.md | `615a9481dd1eda52b982328d585eeed2430d8eb78eed1e0f7e32406df530e616` | 4 | 2 | 3 | 2 |
| 02-bias-and-loss.md | `0933d57e0f7b2ff5cbc37d24f8f1b77ecebdeab7545672a49b54a4eb0a6a6d16` | 4 | 1 | 3 | 1 |
| 03-stationary-points.md | `896225c1f58cc5e25125d09dce28bd476bccfc22ba9986d4ce54bc3539b3259a` | 9 | 1 | 0 | 1 |
| 04-chain-rule.md | `c81c00ee8f7a8a16ec7c002649b0a9759bc43e4ed96c224c12fbe8f2a214dace` | 7 | 1 | 1 | 1 |
| 05-nonlinear-chain.md | `4fd8a353ad122f9149e406c386196c3c3d304675216cab26acda03bc467a5861` | 6 | 1 | 1 | 1 |
| 06-batch-mse.md | `e70599f49b26db79d2626910dc17dd84c6cb3e8e1ed187326b3c3c019a51e0be` | 4 | 1 | 2 | 0 |
| 07-mean-sum.md | `5c015a662f90bfdade2eb140f7035ec05526f2b297673489443c8dadae5b25ae` | 2 | 1 | 1 | 1 |
| 08-dot-product.md | `e76f1bbf71700a1ca448a75e88bcf4a2f3c632b478ae66ad46b289cb9d2ae050` | 4 | 1 | 3 | 1 |

正文与 frontmatter 的私人练习 / session 路径、机器绝对路径、FilePath 元数据、残留相对 Markdown 笔记链接扫描均为 0 命中；常见私钥、访问 token、API key 与密码赋值模式未见命中。公开 noreply 署名不按私人联系方式删除。隐私路径统计针对公开文章，不包含本导入记录为了界定 allowlist 而记载的源路径。

使用站点现有 `katex` dependency，对全部 40 个 TeX payload 调用 `katex.renderToString(inner, { displayMode: true, throwOnError: true })`，40/40 通过；这仅为解析检查，不是数学正确性或浏览器渲染证明。

`git diff --check` 对已跟踪文章报出 6 处 Python 快照原有行尾空白；为遵守代码 payload 保留要求，未自动清理这些源文空白。该检查未通过，不影响上述逐字转换比对结果。

### 操作边界

仅更新上述 8 篇文章并追加本记录；临时转换与定向校验脚本放在仓库外。未改动实现、排序、横幅、配置、测试或 legacy 内容，未提交、推送、SSH 或部署。全量测试、check/build、DOM 检查及发布由主任务负责，本节不声称已完成。

## 2026-11-12 同步：新增 09，复核 01–08

### 本次范围与精确 Allowlist

用户确认同步到博客 Git；本次只读以下 9 个工作区公开笔记。授权包含笔记内已有代码快照，不包含读取私人练习文件。未读取私人笔记索引、学习档案、课堂记录、课程文件、练习文件或其它源笔记，未跟随私人链接，也未触碰未跟踪练习文件。

1. `notes/02-math-numpy/01-prediction-and-loss.md`
2. `notes/02-math-numpy/02-bias-and-loss.md`
3. `notes/02-math-numpy/03-stationary-points.md`
4. `notes/02-math-numpy/04-chain-rule.md`
5. `notes/02-math-numpy/05-nonlinear-chain.md`
6. `notes/02-math-numpy/06-batch-mse.md`
7. `notes/02-math-numpy/07-mean-sum.md`
8. `notes/02-math-numpy/08-dot-product.md`
9. `notes/02-math-numpy/09-cosine-similarity.md`

### 输出与既有文章变化证据

新增 `src/content/posts/llm-learning/math-numpy/09-cosine-similarity.md`，标题与源 H1 完全一致：「09 L2 norm 与 cosine similarity」，slug 为 `llm-math-numpy-09`，分类为 `LLM 学习`，使用 `draft: false`、`lang: zh_CN`、`image: ''`。上一课规范为 `/posts/llm-math-numpy-08/`。

01–08 的源 SHA-256 均与 2026-11-09 记录相同；当前源文按限定规则转换后，也与现有 8 篇博客正文全部一致。因此本次旧文章实际修改数为 0，不做无依据重写；8 篇原 frontmatter、slug、published 与导入附注全部保持不变。本系列由 8 篇变为 9 篇。

### 转换、代码与日期

- 删除新文章初始 H1；删除 3 个私人链接（练习、课堂记录与附录原文件），保留上一课导航和之后的完整附录，不在首个私人尾段处截断全文。
- 仅删除 Python 头部 1 行指向私人练习目录的 `FilePath` 元数据；其余代码、注释、作者、时间戳与原有行尾空格逐字保留。新文章公开 GitHub noreply 署名保留 2 处，全系列共 18 处，不声称邮箱为 0。
- 延续此前博客端授权，仅将 09 的 5 个显式 `latex` 围栏转换为 `$$`，内层 TeX 字符、缩进与换行不改。09 的 1 个 Python 块（除上述元数据行）及 1 个 text 块 payload 均不变；全系列共 45 个公式块、10 个 Python 块、15 个 text 块。
- 新文章 `published` 与文末导入附注均为实际导入日期 `2026-11-12`，不使用代码时间戳或课堂日期作为发布日期，不添加掌握证明或来源已读声明。

### 定向验证与源快照 SHA-256

统一 CRLF / LF 后，逐篇剥离 frontmatter 与导入附注，对照限定公开转换，9/9 正文完全一致；01–08 frontmatter 与附注单独对照操作前快照，8/8 不变。全部 Python / text payload 与源文逐块核对，仅允许删除私人 `FilePath` 行；全部 TeX payload 与原 `latex` 围栏内部逐字一致。使用站点当前 `katex` dependency 直接调用 `renderToString(inner, { displayMode: true, throwOnError: true })`，45/45 解析通过。这不是数学正确性、完整构建或浏览器渲染证明。

| 源文件（相对 `notes/02-math-numpy/`） | SHA-256 | 公式块 | Python 块 | text 块 | 公开转换排除 FilePath 行 |
| --- | --- | --- | --- | --- | --- |
| 01-prediction-and-loss.md | `615a9481dd1eda52b982328d585eeed2430d8eb78eed1e0f7e32406df530e616` | 4 | 2 | 3 | 2 |
| 02-bias-and-loss.md | `0933d57e0f7b2ff5cbc37d24f8f1b77ecebdeab7545672a49b54a4eb0a6a6d16` | 4 | 1 | 3 | 1 |
| 03-stationary-points.md | `896225c1f58cc5e25125d09dce28bd476bccfc22ba9986d4ce54bc3539b3259a` | 9 | 1 | 0 | 1 |
| 04-chain-rule.md | `c81c00ee8f7a8a16ec7c002649b0a9759bc43e4ed96c224c12fbe8f2a214dace` | 7 | 1 | 1 | 1 |
| 05-nonlinear-chain.md | `4fd8a353ad122f9149e406c386196c3c3d304675216cab26acda03bc467a5861` | 6 | 1 | 1 | 1 |
| 06-batch-mse.md | `e70599f49b26db79d2626910dc17dd84c6cb3e8e1ed187326b3c3c019a51e0be` | 4 | 1 | 2 | 0 |
| 07-mean-sum.md | `5c015a662f90bfdade2eb140f7035ec05526f2b297673489443c8dadae5b25ae` | 2 | 1 | 1 | 1 |
| 08-dot-product.md | `e76f1bbf71700a1ca448a75e88bcf4a2f3c632b478ae66ad46b289cb9d2ae050` | 4 | 1 | 3 | 1 |
| 09-cosine-similarity.md | `b2a05bb929c3976f626df7a257f0601560ce3e313b7fe8f3c6172080db424fd5` | 5 | 1 | 1 | 1 |

9 个源文件均在读取前后及写入后重新核对 SHA-256，全部不变。公开文章定向路径扫描未发现私人练习 / session 路径、机器绝对路径、FilePath 元数据或未规范的相对笔记链接；常见私钥、访问 token、API key 与密码赋值模式未见命中。公开 noreply 作者署名保留；扫描不将本记录中用于界定 allowlist 的相对源路径视为文章泄漏。

`git diff --check` 对已跟踪变更通过；另对未跟踪的新 09 使用 `git diff --no-index --check -- NUL src/content/posts/llm-learning/math-numpy/09-cosine-similarity.md`，报告第 127、136 行原 Python 快照行尾空格，结果未通过。为保留代码 payload，不清理这 2 处原文空格。

### 操作边界

仅新增 09 文章并追加本记录；转换与验证脚本置于仓库外，不修改源仓库、旧文章、配置、脚本、UI、横幅或 legacy 文件。未提交、推送、SSH、网络部署或访问 VPS。全量测试、check/build、浏览器与线上检查及 Git 提交/推送由主任务负责；本节不声称这些工作已完成。

## 2026-11-12 再同步：新增 10，复核 01–09

### 本次授权与精确 Allowlist

用户要求「新增一片笔记，全同步一下」。本次仅只读以下 10 个公开笔记；授权包含笔记内已收录的代码快照，不包含导入或读取私人练习文件。没有读取私人索引、学习档案、课堂记录、课程文件或其它源笔记，没有跟随私人链接，没有修改源文件。

1. `notes/02-math-numpy/01-prediction-and-loss.md`
2. `notes/02-math-numpy/02-bias-and-loss.md`
3. `notes/02-math-numpy/03-stationary-points.md`
4. `notes/02-math-numpy/04-chain-rule.md`
5. `notes/02-math-numpy/05-nonlinear-chain.md`
6. `notes/02-math-numpy/06-batch-mse.md`
7. `notes/02-math-numpy/07-mean-sum.md`
8. `notes/02-math-numpy/08-dot-product.md`
9. `notes/02-math-numpy/09-cosine-similarity.md`
10. `notes/02-math-numpy/10-batch-cosine.md`

### 实际输出、转换与日期

新增 `src/content/posts/llm-learning/math-numpy/10-batch-cosine.md`，标题严格使用源 H1「10 batch cosine：每行使用自己的长度」，slug 为 `llm-math-numpy-10`。使用既有 Fuwari 字段，分类为 `LLM 学习`、`draft: false`、`lang: zh_CN`、`image: ''`，description 与 tags 仅描述逐行归一化、广播和检查边界。`published` 与导入附注采用本机已核对的实际导入日期 `2026-11-12`，不把代码时间戳当作发表或授课日期。

01–09 的源 SHA-256 与上一次记录全部相同，限定公开转换后与对应既有正文 9/9 一致，因此旧文章实际修改数为 0；没有重写旧文章，原 frontmatter、published、slug 与导入附注均保持不变。本系列从 9 篇增加为 10 篇。

- 删除新文章初始 H1，删除练习、课堂记录、原文件的 3 个私人链接；同一行的上一课保留并改为 `/posts/llm-math-numpy-09/`。转换器支持两位编号（包括 10），不再仅匹配 01–09。
- 保留完整附录，仅删除 Python 头部指向私人练习目录的 1 行 `FilePath`；其余可执行代码、注释、作者、时间戳、原始空白与知识说明均不改写，也未运行这些代码。公开 GitHub noreply 署名新增 2 处、全系列共 20 处。
- 仅将新文章的 1 个显式 `latex` 围栏转换为 `$$`，TeX payload 原样保留；普通 Python 与 text 围栏、内容和空白不变。没有静默修订数学或代码，没有补写学生掌握或来源已读声明。

### 定向验证与源快照 SHA-256

统一 CRLF / LF 后逐篇剥离 frontmatter 和导入附注，与限定公开转换逐字比较，10/10 通过。01–09 的 frontmatter 和附注另与操作前快照对照，9/9 不变。全部普通代码 payload（仅允许删除私人 FilePath 行）和 TeX payload 逐块比对通过。10 个源文件在读取前后及写入后复核 SHA-256，全部不变。

| 源文件（相对 `notes/02-math-numpy/`） | SHA-256 | 公式块 | Python 块 | text 块 | 排除 FilePath 行 |
| --- | --- | --- | --- | --- | --- |
| 01-prediction-and-loss.md | `615a9481dd1eda52b982328d585eeed2430d8eb78eed1e0f7e32406df530e616` | 4 | 2 | 3 | 2 |
| 02-bias-and-loss.md | `0933d57e0f7b2ff5cbc37d24f8f1b77ecebdeab7545672a49b54a4eb0a6a6d16` | 4 | 1 | 3 | 1 |
| 03-stationary-points.md | `896225c1f58cc5e25125d09dce28bd476bccfc22ba9986d4ce54bc3539b3259a` | 9 | 1 | 0 | 1 |
| 04-chain-rule.md | `c81c00ee8f7a8a16ec7c002649b0a9759bc43e4ed96c224c12fbe8f2a214dace` | 7 | 1 | 1 | 1 |
| 05-nonlinear-chain.md | `4fd8a353ad122f9149e406c386196c3c3d304675216cab26acda03bc467a5861` | 6 | 1 | 1 | 1 |
| 06-batch-mse.md | `e70599f49b26db79d2626910dc17dd84c6cb3e8e1ed187326b3c3c019a51e0be` | 4 | 1 | 2 | 0 |
| 07-mean-sum.md | `5c015a662f90bfdade2eb140f7035ec05526f2b297673489443c8dadae5b25ae` | 2 | 1 | 1 | 1 |
| 08-dot-product.md | `e76f1bbf71700a1ca448a75e88bcf4a2f3c632b478ae66ad46b289cb9d2ae050` | 4 | 1 | 3 | 1 |
| 09-cosine-similarity.md | `b2a05bb929c3976f626df7a257f0601560ce3e313b7fe8f3c6172080db424fd5` | 5 | 1 | 1 | 1 |
| 10-batch-cosine.md | `6674c6306e4e6c9b16ae2dcb8fc5174397268f025018db6337e293bad97b5ae8` | 1 | 1 | 3 | 1 |

全系列共 46 个公式块、11 个 Python 块、18 个 text 块，转换排除私人 FilePath 共 11 行。使用站点已有 `katex` dependency，对全部 TeX payload 调用 `renderToString(inner, { displayMode: true, throwOnError: true })`，46/46 解析通过；这不是数学正确性、完整构建或浏览器渲染证明。

公开正文定向扫描未发现私人练习 / session 路径、机器绝对路径、FilePath 元数据或未规范的相对笔记链接；常见私钥、访问 token、API key、密码赋值与非 noreply 联系地址扫描未见命中。公开 noreply 署名保留；本记录中的 allowlist 相对路径不属于正文隐私残留。

`git diff --check` 对已跟踪变更通过。对未跟踪新文章执行 `git diff --no-index --check -- NUL src/content/posts/llm-learning/math-numpy/10-batch-cosine.md`，报告第 131、153 行源 Python 快照原有行尾空格，结果未通过；为保留代码 payload 不清理这 2 处空白。

### 操作边界

仅新增 10 文章并追加本记录。临时脚本 `notes-sync-10-20261112.mjs` 与独立 state 在仓库外，未覆盖上次证据。未修改源仓库、既有文章、UI、配置、脚本、测试或 legacy 基线，未提交、推送、SSH、部署或访问 VPS。全量测试、check/build、浏览器检查、Git 提交/推送及获授权后的 VPS 操作由主任务负责，本节不声称已完成。


## 2026-11-14 同步：新增 11，复核 01–10

### 精确 Allowlist 与输出

本次仅只读下列 11 个工作区公开笔记；授权包括笔记内已有代码快照，不包括读取私人练习实现。未读取私人索引、学习档案、课堂记录、课程文件或其它源笔记，未跟随私人链接，源文件未修改。

1. `notes/02-math-numpy/01-prediction-and-loss.md`
2. `notes/02-math-numpy/02-bias-and-loss.md`
3. `notes/02-math-numpy/03-stationary-points.md`
4. `notes/02-math-numpy/04-chain-rule.md`
5. `notes/02-math-numpy/05-nonlinear-chain.md`
6. `notes/02-math-numpy/06-batch-mse.md`
7. `notes/02-math-numpy/07-mean-sum.md`
8. `notes/02-math-numpy/08-dot-product.md`
9. `notes/02-math-numpy/09-cosine-similarity.md`
10. `notes/02-math-numpy/10-batch-cosine.md`
11. `notes/02-math-numpy/11-softmax.md`

新增 `src/content/posts/llm-learning/math-numpy/11-softmax.md`，标题严格使用源 H1「11 softmax：从分数到概率」，slug 为 `llm-math-numpy-11`，分类为 `LLM 学习`，`draft: false`、`lang: zh_CN`、`image: ''`；description 与 tags 仅描述 softmax、数值稳定性和验证边界。上一课为 `/posts/llm-math-numpy-10/`，相对笔记链接转换另以两位编号 11 用例验证。

01–10 的源 SHA-256 与上次记录全部一致，限定转换后的公开正文与既有文章 10/10 一致；旧文章实际修改数为 0、未变化数为 10，10 篇文件的全部字节（含 frontmatter、原发布时间、slug 和导入附注）保持不变。本系列由 10 篇变为 11 篇。

### 转换、日期与边界

- 仅删除首个 H1、私人练习 / session / 原文件链接及私人 FilePath 元数据行；同一行上一课导航保留并规范为站内路径，不在首个私人链接处截断附录。新文章删除 3 个私人链接和 1 行 FilePath。
- 新文章 5 个显式 latex 围栏仅转换分隔符为 `$$`，TeX payload 原样保留。普通 Python / text 围栏及其 payload（除上述 FilePath 行）逐字保留，包括原有行尾空白；完整附录、教师归因、来源核对状态、无学生阅读证明与验证范围说明全部保留。没有修订算法或数学，没有运行学生 Python。
- 新文章保留 2 处公开 GitHub noreply 署名，全系列共 22 处；不将它们误报为私人联系方式。
- 新文章 published 和文末附注采用本次实际导入日期 `2026-11-14`，不是授课日期或代码时间戳；旧文章日期不变，不添加 updated 或掌握声明。

### 定向验证与源快照 SHA-256

使用仓库外 Python 标准库脚本执行统一换行后的 source→output 精确比对，11/11 正文一致；全部普通代码和 TeX payload 逐块比对通过。读取后和写入后再次核对全部源文件字节及 SHA-256，11/11 不变。下表为本次完整 allowlist 快照：

| 源文件（相对 `notes/02-math-numpy/`） | SHA-256 | 公式块 | Python 块 | text 块 | 排除 FilePath 行 |
| --- | --- | --- | --- | --- | --- |
| 01-prediction-and-loss.md | `615a9481dd1eda52b982328d585eeed2430d8eb78eed1e0f7e32406df530e616` | 4 | 2 | 3 | 2 |
| 02-bias-and-loss.md | `0933d57e0f7b2ff5cbc37d24f8f1b77ecebdeab7545672a49b54a4eb0a6a6d16` | 4 | 1 | 3 | 1 |
| 03-stationary-points.md | `896225c1f58cc5e25125d09dce28bd476bccfc22ba9986d4ce54bc3539b3259a` | 9 | 1 | 0 | 1 |
| 04-chain-rule.md | `c81c00ee8f7a8a16ec7c002649b0a9759bc43e4ed96c224c12fbe8f2a214dace` | 7 | 1 | 1 | 1 |
| 05-nonlinear-chain.md | `4fd8a353ad122f9149e406c386196c3c3d304675216cab26acda03bc467a5861` | 6 | 1 | 1 | 1 |
| 06-batch-mse.md | `e70599f49b26db79d2626910dc17dd84c6cb3e8e1ed187326b3c3c019a51e0be` | 4 | 1 | 2 | 0 |
| 07-mean-sum.md | `5c015a662f90bfdade2eb140f7035ec05526f2b297673489443c8dadae5b25ae` | 2 | 1 | 1 | 1 |
| 08-dot-product.md | `e76f1bbf71700a1ca448a75e88bcf4a2f3c632b478ae66ad46b289cb9d2ae050` | 4 | 1 | 3 | 1 |
| 09-cosine-similarity.md | `b2a05bb929c3976f626df7a257f0601560ce3e313b7fe8f3c6172080db424fd5` | 5 | 1 | 1 | 1 |
| 10-batch-cosine.md | `6674c6306e4e6c9b16ae2dcb8fc5174397268f025018db6337e293bad97b5ae8` | 1 | 1 | 3 | 1 |
| 11-softmax.md | `269f217485f56cf4d55fcc931d19c177e826efc50370d855d8beb756b26ebd4f` | 5 | 1 | 1 | 1 |

全系列共 51 个公式块、12 个 Python 块、19 个 text 块，排除私人 FilePath 共 12 行。11 篇代码围栏配对、display math 分隔符配对、普通代码外 inline dollar 配对诊断通过，无残留 latex 围栏。隐私扫描针对公开文章正文和 frontmatter：私人路径、机器绝对路径、FilePath、未规范相对笔记链接、常见私钥 / token / API key / 密码赋值和非 noreply 邮箱均为 0 命中；该扫描不是对所有潜在秘密的完备证明。

此前记录中 01–10 的 46 个相同 TeX payload 已通过 KaTeX 解析，本次仅复用该历史证据，不声称重新解析。临时 clone 未安装依赖，本次未调用 KaTeX；新 11 的 5 个公式解析及完整测试 / check / build 留给主任务的 GitHub CI，不声称已通过；分隔符诊断不等于 KaTeX 解析或数学正确性证明。

### 操作边界

仅新增上述 11 文章并追加本记录，临时脚本和证据置于仓库外独立的 notes-sync-11-20261114 名称下，未覆盖旧证据。未重建已删除的原博客目录，未修改源仓库、既有文章、UI、配置、脚本、依赖或 legacy 文件；未执行 git 写操作、提交、推送、SSH、密钥操作、网络部署或访问 VPS。主任务负责产物阅读复核、GitHub CI、Pages 线上验证与提交 / 推送。


## 2026-11-18 同步：新增 12、13

- 仅核对 `notes/02-math-numpy/` 下 01–13 知识笔记。01–11 源 SHA-256 与 2026-11-14 的对应记录全部一致，既有博客文章不改。未读取私人链接目标、练习文件、学习档案或笔记索引。
- 两篇新文沿用原 H1 标题，slug 为 `llm-math-numpy-12`、`llm-math-numpy-13`，实际导入日期为 `2026-11-18`。12 保留上一篇至 11；13 保留 OpenStax 来源和代码快照说明。
- 规范化换行，移除重复 H1、共 5 个私人链接、2 行私有 `FilePath` 与 12 代码头部 1 行非技术性个人备注。保留公开作者署名、公式内容、技术正文和可执行代码；公式分隔符由 `latex` 围栏改为 `$$`。未运行或修改学生代码。

| 源文件（相对 `notes/02-math-numpy/`） | SHA-256 | 公式块 | Python 块 | text 块 |
| --- | --- | --- | --- | --- |
| 12-batch-softmax.md | `686b282dbcb3626b8d1a2a69cba682ebfede7d0b13ec5c375c19cdf14d556641` | 4 | 1 | 1 |
| 13-expectation.md | `c2079e8ef8b3c29f4b4b9f2ede1b43a74507a607e65c134d58916b3e0ae5ee8e` | 1 | 1 | 0 |

逐块核对转换后的公式、代码及私人路径；13 个源文件哈希未变。完整构建及线上渲染另由 Pages 发布验证，本轮不部署 VPS。


## 2026-12-14 同步：新增 14、15

- 复核 `notes/02-math-numpy/` 中 01–13 的源文件 SHA-256，均与前次记录一致；既有文章未改动。仅新增下列两篇，保留原题，按导入日发布。
- 公开版保留 OpenStax 出处、前课站内链接、公式、表格和代码快照。14 保留教师示范（L4）及不计独立实现的说明；15 保留沿用示范结构的归因。
- 将 `latex` 围栏改为 `$$`，移除私人课堂和练习链接、代码头中的本机路径及个人备注，去掉 15 中指向已移除路径的提示。未改动可执行代码或源笔记。

| 源文件（相对 `notes/02-math-numpy/`） | SHA-256 | 公式块 | Python 块 | text 块 |
| --- | --- | --- | --- | --- |
| 14-variance.md | `feef4b62741635672b9e71f474797e8ce4f53d575202bfc1372fd30953f21a00` | 1 | 1 | 1 |
| 15-standard-deviation.md | `06333734ed8b3ffad8a9c4cc0ba820f6a3a416b5e8920dbb7bd70e25661387f0` | 2 | 1 | 1 |
