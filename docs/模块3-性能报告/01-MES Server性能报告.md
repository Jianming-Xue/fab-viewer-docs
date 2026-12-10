# 功能 1 · MES Server Rule Report

| 项 | 内容 |
|---|---|
| 模块 | 模块 3 · 性能报告 |
| 使用者 | IT 运维 |
| 状态 | **已冻结** |

**入口**：**`performance-report` 模块 → 一级菜单 `Performance Report`（性能报告）→ 本页 `MES Server Rule Report`（MES 服务 Rule 性能报告）**；权限＝**仅菜单级（功能级）** —— 全页面无其他控件权限，见 §1.1。

> 字段与取值一律以 `04-后台链路与数据模型.md` 为准；本文只记「哪个条件触发」。

---

## 一、功能定位

| 项 | 内容 |
|---|---|
| 干什么 | 按条件把落成块的 Rule 执行日志**聚合**成一张性能报告：上半三块 Chart、下半聚合表格；另可展开 Top 500 单条 Rule 表格看耗时明细 |
| 页面布局 | 自上而下：**搜索区** → **Rule Report 卡片**（上半 Chart 图区 + 下表 Rule List 表格）；`Top 500` 开关打开时，卡片下方再出一张 **Top 500 表格** |
| 报告对象 | 上表＝`Server Category + Rule Name` 聚合行；下表＝耗时排名靠前的单个 Rule 明细行 |
| 数据来源 | 两张表都由「时间 + Env + Server Category（下表再加 Rule Name）」限制出的**块文档原始数据**聚合 / 取数，见 §4.1 / §5.1 |

### 1.1 菜单位置与权限

| 项 | 内容 |
|---|---|
| 前端模块 | **`performance-report`** |
| 一级菜单 | **`Performance Report`**（性能报告） |
| 本页 | **`MES Server Rule Report`**（MES 服务 Rule 性能报告） |
| 权限方式 | **仅菜单级（功能级）** —— 有菜单权限才可进入、使用本页 |
| 控件权限 | **全页面无其他控件权限** —— Search、Export、Full Log、Rule Log、Top 500、侧边展开、Hang Info 弹窗、图表下载为图片一律不单独设权限点，进菜单即可用（同模块1功能1「读类不单独设权限」） |

> 口径：**无控件权限点 ≠ 无按钮** —— 按钮都存在，只不额外设权限。

---

## 二、Search 卡片

### 2.1 构成与排布

- 共 **5 个条件 + 1 个按钮**，平铺一行：开始时间、结束时间、Environment、Server Category、Rule Result、`Search`
- 下方出 **Rule Report 卡片**（§三）

### 2.2 检索条件（5 项）

| # | 控件 | 必填 | 取值来源 | 过滤块文档字段 | 匹配方式 | 不填 / 不选 |
|---|---|---|---|---|---|---|
| 1 | 开始时间 | **是** | 时间选择器 | `START_TIME` | 区间下界 | — |
| 2 | 结束时间 | **是** | 时间选择器 | `START_TIME` | 区间上界 | — |
| 3 | Environment | **是** | 下拉，同模块1接口（§2.4） | `ENV` | 等值 | — |
| 4 | Server Category | 否 | 下拉，同模块1接口（§2.4） | `SERVER_CATEGORY` | 等值 | 不过滤 |
| 5 | Rule Result | 否 | 下拉，同模块1接口（§2.4） | `RULE_RESULT` | 等值 | 不过滤 |

> **必填只有「时间 + 环境」** —— Server Category、Rule Result 选填。
>
> 这 5 项即**上表**的全部查询条件（§4.1）；**下表**在此基础上再加 `Rule Name`（§5.3）。

**Rule Result 下拉的作用**：过滤块文档的 `RULE_RESULT` 列（原值，PASS / CANCELRULE / …，开放集合）。选中某一结果后，进聚合的块全是该结果 —— 此时上表 `Success CNT` = `Count`、`Failed CNT` = 0（或反过来），**这是预期行为**，不做特殊处理。

### 2.3 时间细则

| 项 | 口径 |
|---|---|
| 过滤 | `开始时间 ≤ START_TIME ≤ 结束时间`（闭区间）；**时间卡的是块的 `START_TIME`**，不是块结束时间、也不是行时间 |
| 初始值 | 结束时间 = 当前时刻；开始时间 = 当前时刻 − 1 小时 |
| 校验 | 任一值变化后即时校验：`开始时间 ≤ 结束时间`（同分钟合法）；两者差值 **≤ 30** |
| 传参格式 | `yyyyMMddHHmmss`（14 位）；界面只给到分钟，**秒位补 `00`** 由前端传参前完成 |

> 跨度上限为 **30 天**（闭区间差值 ≤ 30 天）。

### 2.4 下拉候选来源

Environment / Server Category / Rule Result 三个下拉**与模块1功能1使用相同接口**（Misc，本功能只消费、不复刻规格）：

| 控件 | 接口 |
|---|---|
| Environment | `GET /telemetry-hub/api/v1/sys_misc/env/list` |
| Server Category | `GET /telemetry-hub/api/v1/sys_misc/server_category/list` |
| Rule Result | 同模块1功能1的 Rule Result 下拉接口 |

> 接口异常时下拉为空、不阻断页面其他部分；权威定义见模块5 `02-System Misc.md` §4.4。

### 2.5 Search

| 项 | 口径 |
|---|---|
| 前置校验 | 开始时间 / 结束时间 / Environment 任一为空、或时间不合法 → 拦住，不发请求 |
| 触发范围 | 点一次 `Search` → **上表重查第一页**（`cursor` 空串）+ **左饼图刷新**（接口 2，只吃搜索条件）；中 / 右图随选中行走（§3.6），中图就地算、右图调接口 3 |
| Top 500 | 是否连带查下表，取决于开关状态，见 §5.2 |

---

## 三、Chart 图区

### 3.1 卡片构成

| 项 | 口径 |
|---|---|
| 位置 | 搜索区下方 |
| 上半 | **Chart 图区**，左 / 中 / 右并排三块（§3.2 ~ §3.4） |
| 三图主标题（通用） | **`环境名 : Server Category`**，冒号间隔；**未选 Server Category 时只显示环境名**。副标题各有不同（左＝`All Rules Cost`，中 / 右＝选中行 `Rule Name`） |
| 三图通用操作 | **每个图表都支持下载为图片**（左饼图 / 中嵌套饼图 / 右柱状各带下载入口）；不单独设权限点（§1.1）。中 / 右图未选中行时整块隐藏，其下载入口随之不可用 |
| 下半 | **上表 Rule List 表格**（§四） |
| 下方控件 | Export / Top 500 两个控件（§4.5） |
| 卡片外 | Top 500 开关打开时，下方再出一张 **Top 500 表格**（§五） |

### 3.2 左 · 全部 Rule 耗时占比饼图

| 项 | 口径 |
|---|---|
| 显示条件 | **常显** —— 不依赖表格是否选中行 |
| 主标题 | **`环境名 : Server Category`**（冒号间隔）；**未选 Server Category 时只显示环境名**（三图同规则，见 §3.1） |
| 副标题（小字） | 固定文案 **`All Rules Cost`** |
| 内容 | **当前搜索条件下全部 Rule 的耗时占比**饼图 |
| 分档依据 | 按 **`Total` 字段**（该行总耗时，§4.2）分档 |
| 5 档 | ① ≤ 1 秒 ② > 1 且 ≤ 3 秒 ③ > 3 且 ≤ 10 秒 ④ > 10 且 ≤ 60 秒 ⑤ > 60 秒 |
| 占比口径 | **按条数占比** —— 各档 `count` ÷ `totalCount` |
| 选中联动 | **不随表格选中变化** —— 恒为全量口径 |

### 3.3 中 · 选中行嵌套饼图（MES / Locked / Called）

| 项 | 口径 |
|---|---|
| 显示条件 | **仅当上表选中一行时显示；未选中时整块隐藏** |
| 主标题 | **`环境名 : Server Category`**（冒号间隔）；**未选 Server Category 时只显示环境名**（§3.1） |
| 副标题（小字） | **选中行的 `Rule Name`** |
| 图形结构 | **圆环 + 内嵌饼图**（doughnut 嵌套 pie），分内 / 外两层 |
| **内饼**（粗分） | 两份：① `MES + Locked` 合计耗时占比 ② `Called` 外部系统耗时占比 |
| **外环**（细分） | 把 `MES + Locked` 再拆：**MES 自身逻辑耗时占比** + **每个 Locked 对象各自的耗时占比**（按对象分多片） |
| 字段换算 | `Called` = `Total Called`；`MES + Locked` = `Total` − `Total Called`；`MES 自身` = `Total` − `Total Locked` − `Total Called`；各 Locked 对象之和 = `Total Locked`（§4.2 / §4.3） |
| 耗时拆分 | 仅 MES / Locked / Called 三部分，**不含 Server Hang** |
| 取数 | **前端从接口 1 选中行的出参就地算**（三个 Total + Locked 对象明细已在接口 1 出参里，§7.0），不按块重算、**不另调接口** |
| 未选中 | 整块**隐藏**；无「0 / 空环」占位 |
| 外环范围 | 取选中行 `costBreakDown` 的**全部 `item=LOCK` 项**，不受 §4.3 抽屉勾选影响 |

### 3.4 右 · 选中行四条横向比例柱状图

| 项 | 口径 |
|---|---|
| 显示条件 | **仅当上表选中一行时显示；未选中时整块隐藏** |
| 主标题 | **`环境名 : Server Category`**（冒号间隔）；**未选 Server Category 时只显示环境名**（§3.1） |
| 副标题（小字） | **选中行的 `Rule Name`** |
| 横坐标 | 固定刻度 **0% / 20% / 40% / 60% / 80% / 100%**，不随数据变 |
| 比例显示 | **每条柱都显示其比例数值** |

自上而下 **6 条**，均为「上表选中某一行」后的比率。每条的说明文字 = **选中行的 `Server Category` + 后缀**（见「柱说明」列）；**每条都要显示比例**。

| # | 柱说明（自上而下） | 计算方 | 口径 |
|---|---|---|---|
| 1 | `{Server Category} Count Rate` | **后端算，前端只展示** | 选中行的**请求总数（Count）** ÷ 搜索条件下**过滤出来的相同 Server Category 的块文档数** |
| 2 | `{Server Category} Cost Rate` | **后端算，前端只展示** | 选中行的**请求总耗时（Total）** ÷ 过滤出来的相同 Server Category 块文档的**总耗时** |
| 3 | `{Server Category} Cost Rate(MES)` | **后端算，前端只展示** | 选中行的 **MES 逻辑耗时（除 Called 之外的其他部分）** ÷ 过滤出来的相同 Server Category 块文档的**总 MES 逻辑耗时** |
| 4 | `Rule Success` | **前端算** | 选中行的**成功数（Success CNT）** ÷ 选中行的**请求总数（Count）** |
| 5 | `Check Point` | **前端直接显示，不算** | 选中行的 **Check Point 列**（接口 1 出参 `checkpoint`），0~1 ×100 显示 % |
| 6 | `Check Point(MES)` | **后端算，前端只展示** | 选中行内**每条块文档用 MES 耗时（总耗时去除 Called 外部系统耗时）**与检查点比较，`≤` 记达成；**达成条数 ÷ 选中行 count**（接口 3 出参 `checkPointMes`） |

> ①②③ 的分母口径：**「过滤出来的相同 Server Category 的块文档」**（即经搜索区时间 + Env + Server Category + Rule Result 过滤后的块文档，再按 Server Category 限定），非全量、非仅聚合行；④ ⑥ 仅用**选中行自己**的块文档 / 计数，与「相同 CAT 全量」分母无关；⑤ 前端直接取选中行 `checkpoint` 显示、不调用接口。
> ⑥ 的检查点选择、单条判定、缺省达标口径**同接口 1 的 Check Point**（§7.1「Inline 达成率」）：Inline 行用 `InlineCostCheckPoint`、非 Inline 行用 `OfflineCostCheckPoint`，**逐条耗时改用 MES 耗时**（块 `TOTAL_COST_MS − 该块 Called 耗时`）÷1000 转秒后比较，`≤` 记达成；达成率 = 达成条数 ÷ 选中行 count。检查点取不到时按达标（达成率 = 1）。

### 3.5 图表数据来源（三块图分开）

三块图的触发时机与数据依赖不同，**分开取数**：

| 图 | 取数方式 | 触发时机 |
|---|---|---|
| 左饼图（§3.2） | **接口 2**（后端聚合，只吃搜索条件、不带选中行） | 点 `Search` 时刷新；常显 |
| 中嵌套饼图（§3.3） | **前端从接口 1 选中行就地算**（不另调接口） | 选中行切换时重算 |
| 右柱状（§3.4） | **接口 3** 给柱 1~3（`cal_rate` 原三条）+ 柱 6 `checkPointMes`（后端算，吃搜索条件 + 选中行）；柱 4 `Rule Success`、柱 5 `Check Point` 前端自算（取接口 1 选中行） | 选中行切换时刷新 |

> 三块图按触发时机与数据依赖分开取数：中图数据随接口 1 出参返回、无需独立接口；左图只吃搜索条件、右图依赖选中行，各自独立成接口（§7.0）。

### 3.6 选中联动

| 项 | 口径 |
|---|---|
| 触发 | **上表**单选一行 |
| 联动范围 | 中嵌套饼图（§3.3）、右柱状（§3.4）跟着切换；两者副标题同步为选中行 `Rule Name` |
| 选中解除 | 无任何选中行时，中 / 右两图**整块隐藏**（§3.3 / §3.4） |
| 不联动 | 左饼图（§3.2）恒为全量、常显；下表选中不驱动 Chart |

---

## 四、上表 · Rule List 表格

### 4.1 粒度与数据来源

| 项 | 口径 |
|---|---|
| 粒度 | 一行 = **一个 `Server Category + Rule Name` 聚合**（不是单次执行、不是单块） |
| 查询条件 | **Start + End Time + Environment + Server Category + Rule Result**（即搜索区 5 项，§2.2） |
| 数据来源 | 由上述条件限制出的**块文档原始数据聚合**而来 |
| 时间卡点 | 块的 `START_TIME`（§2.3） |
| Rule Result | 下拉选中时先按 `RULE_RESULT` 过滤块，再聚合（§2.2） |

### 4.2 列（17 列，顺序固定，从左到右）

| # | 列名 | # | 列名 |
|---|---|---|---|
| 1 | Server Category | 10 | P95 |
| 2 | Rule Name | 11 | P90 |
| 3 | **Inline** | 12 | Min |
| 4 | **Check Point** | 13 | Total |
| 5 | Count | 14 | Average |
| 6 | Success CNT | 15 | STDEV |
| 7 | Failed CNT | 16 | Total Locked |
| 8 | Max | 17 | Total Called |
| 9 | P98 | | |

> 列义 / 算法见 §7.1，单位毫秒存 / 秒显。**Inline / Check Point 紧跟 Rule Name（列 3 / 4，Count 之前）**：Inline 出 `true` / `false`；**Check Point 显示为百分比**（达成率 `0~1` ×100 带 `%`，如 `0.94` → `94%`）。

### 4.3 侧边展开（动态耗时列 · 两表公用）

**两表公用一个侧边抽屉**：上表（Rule List）与下表（Top 500）**共用同一个**动态列选择抽屉 —— 勾选一次，两张表**同时**展开对应的动态耗时列（不必各配一次）。

| 项 | 口径 |
|---|---|
| 公用范围 | **上表 + 下表共用同一个侧边抽屉**、同一份勾选状态；勾选结果同时作用于两张表 |
| Lock 对象 | 选中每个 Lock 对象 → 两表都出该对象**总耗时**列，如 `Locked EQP` = 锁 EQP 的总耗时 |
| 外部系统 | 选中调用特定外部系统 → 两表都出该系统**总耗时**列 |
| 候选来源 | 同模块1功能1（`sys_misc/lock_object/list` / `sys_misc/call_sys/list`，Misc 只消费） |
| 记忆 | 同模块1功能1（记住上次勾选，存浏览器本地） |
| 点确认后 | 同模块1功能1 —— 不重查接口，按已加载行就地重渲染列（两表同时重渲染） |

### 4.4 翻页（游标式逐批加载）

| 项 | 口径 |
|---|---|
| 形态 | **游标式逐批加载**（同模块1功能1 §3.1）—— 无页码、无分页组件、无总条数 |
| 每批条数 | **上表 100 条 / 下表 50 条**，后端定，前端不传（两表批数不同） |
| 首次入参 | 查询条件 + `cursor` = **空串** → 查第一批（上表 100 条 / 下表 50 条） |
| 触底加载 | 往下滑动到**最底部**时加载下一批；仅当上一次 `cursor` 非空、且无在途请求时触发 |
| 再调入参 | 查询条件不变；`cursor` = 上一次返回原样回传（前端不解析） |
| 追加方式 | 新结果追加到底部，保持滚动位置 |
| 取完 | `cursor` 空串后显示「搜索完毕」，不再调 |

> **两张表格都用游标式逐批加载**（同模块1功能1），但**每批条数不同**：上表 **100 条/批**（聚合行），下表 **50 条/批**（Top 500 明细，共 500 条 = 10 批取完）。

### 4.5 表格下方控件（从左到右）

| # | 控件 | 口径 |
|---|---|---|
| 1 | `Export` | 导出**表格内容到 Excel**；导出时**展开全部 Locked 对象与 Called 子系统**（不论界面勾选了哪些动态列），见 §4.6 |
| 2 | `Top 500` 开关 | 打开 → 卡片下方**增加显示 Top 500 表格**（§五）；关闭 → 隐藏 |

### 4.6 Export 展开口径（两张表通用）

| 项 | 口径 |
|---|---|
| 范围 | **上表、下表两张表格的 `Export` 都适用** |
| 动态列 | 导出时**把全部 Locked 对象、全部 Called 子系统都展开成列** —— 与界面上侧边抽屉勾选了哪些无关 |
| 内容 | 导出表格内容到 Excel |

---

## 五、Top 500 表格（下图）

### 5.1 定位与数据来源

| 项 | 口径 |
|---|---|
| 显示条件 | `Top 500` 开关打开时，显示在**当前 Rule Report 卡片下方**（新增一张表格） |
| 内容 | **Search 条件下耗时排名靠前的 500 个块文档**的信息 —— 每行 = **单个 Rule 的明细**（对应一个块文档），不是聚合行 |
| 查询条件 | **上表 5 项条件 + `Rule Name`**（即 Start / End Time + Environment + Server Category + Rule Result + Rule Name），见 §5.3 |
| 翻页 | **游标式逐批加载**，同 §4.4（**每批 50 条**、`cursor` 空串查第一批、触底加载）；总量 500 条 = **10 批取完** |
| 导出 | 同 §4.6 —— Export 时展开全部 Locked / Called 子系统 |

### 5.2 触发与查询时机（4 种情况）

| # | 场景 | 是否调下表接口 |
|---|---|---|
| 1 | 点 `Search` 查询时，**还未打开** Top 500 开关 | **不调用**接口查询下表数据 |
| 2 | 点 `Search` 查询时，**已打开**开关（表格已显示） | **调用**接口查**第一批 50**（`cursor` 空串） |
| 3 | **未点 `Search`** 就打开 Top 500 开关 | **不查询**，只显示表格（空表） |
| 4 | 点 `Search` 查询**之后**再打开 Top 500 开关 | **调用**接口查**第一批 50**（`cursor` 空串） |

> 归纳：**只有「已存在一次有效 Search 结果」且「开关为开」时才查** —— 情况 2 / 4 查第一批，情况 1 / 3 不查。

### 5.3 表格自带条件

| 项 | 口径 |
|---|---|
| 条件 | 一个 **`Rule Name` 输入框** + 一个 **`Refetch` 按钮** |
| Rule Name | **精确查找**（不做前缀 / 模糊）；这是下表在上表 5 项条件之外**增加**的过滤 |
| 入参 | 在 §5.2 的**情况 2、4** 调接口时，若 Rule Name **有值**，需把 `rule name` **作为入参**传给接口 |
| 空值 | Rule Name 为空则不带该入参 |
| Refetch | 按当前 Rule Name 重新查第一批（`cursor` 空串） |

### 5.4 列（12 列，顺序固定，从左到右）

| # | 列名 | # | 列名 |
|---|---|---|---|
| 1 | Start Time | 7 | Total Locked |
| 2 | End Time | 8 | Total Called |
| 3 | Server ID | 9 | Hang Info |
| 4 | Rule Name | 10 | Rule Result |
| 5 | Cost Time | 11 | Host IP |
| 6 | MES Cost Time | 12 | TID |

> `Hang Info` 列**与模块1功能1保持一致**；`Host IP` 名称**与全局栏位名称保持一致**。MES Cost Time 口径同 §3.3。列义 / 单位见 §5.4 / §7.4。

### 5.5 表格下方按钮（从左到右）

| # | 按钮 | 口径 |
|---|---|---|
| 1 | `Full Log` | 同模块1功能1 —— 调接口取该块完整日志（块级全量），配合日志查看 |
| 2 | `Rule Log` | 同模块1功能1 —— 用选中行的块 `blockId` 调 `GET /telemetry-hub/api/v1/rule_info/detail`，打开 **Rule Info Detail 弹窗**（游标逐批取日志行） |
| 3 | `Export` | 导出表格内容到 Excel；导出时展开全部 Locked / Called（§4.6） |

> Full Log / Rule Log 的完整行为口径复用模块1功能1 §4.2 / §5.3；本功能不另立规格。

### 5.6 Hang Info 弹窗

| 项 | 口径 |
|---|---|
| 触发 | 下表某行 `Hang Info` **> 0** 时，点击该单元格**依然弹出 hang info 弹窗** |
| 口径 | **与模块1功能1保持一致**（hang 明细列表，按 `startTime` 升序、不分页） |
| 为 0 | 不弹窗 |

### 5.7 表头排序

**只对 Top 500 表（下表）生效** —— 点表头在指定列上切换排序。**前端排序**：只对**当前已加载的行**排，不触发接口、不跨批、不影响游标与后端返回顺序。

| 项 | 口径 |
|---|---|
| 可排序列 | ① `Cost Time`；② **所有已显示的动态耗时列** —— Locked 对象列 + Called 外部系统列（前提：该列已通过 §4.3 公用侧边抽屉勾选显示）；③ `Hang Info`（即「Server Hang」，按 hang 数量/耗时排） |
| 不可排 | 其余固定列（Start/End Time、Server ID、Rule Name、MES Cost Time、Total Locked、Total Called、Rule Result、Host IP、TID）表头**不支持**排序 |
| 计算方 | **前端**就地对已加载行排序，不发新请求；翻批加载的新行并入后按当前排序键继续排 |
| 方向切换 | **升 → 降 → 取消**三态循环；点一下升序、再点降序、第三下取消 |
| 取消态 | 恢复接口原始顺序（即 Top 500 耗时排名降序） |
| 默认态 | 未点任何表头 = 无排序，保持后端返回的耗时降序 |
| 作用范围 | 只改显示顺序，不改过滤、不改导出内容（Export 仍按 §4.6 展开全部动态列） |


---

## 六、前后端职责（聚合口径）

| 方 | 职责 |
|---|---|
| **后端** | 查块 → 过滤（`START_TIME` / `ENV` / `SERVER_CATEGORY` / `RULE_RESULT`）→ 出四份数据：① 接口 1 按 `serverCategory + ruleName` 聚合出上表 17 列（含每行 `costBreakDown[]`），并读 System Misc 三项配置算每行的 Inline / Check Point 两列（达成率，Check Point 前端显示为 %）；② 接口 2 按 `Total` 分 5 档出各档 `count`；③ 接口 3 按选中行算右柱状前 3 条比率 + `Check Point(MES)`；④ 接口 4 出 Top 500 明细 12 列。复用接口 5~9 提供下拉候选、动态列候选与日志 / Hang 弹窗 |
| **前端** | 三块图渲染（左饼图显示各档占比、中嵌套饼图**从接口 1 选中行就地算**、右柱状柱 1~3 + 柱 6 显示、柱 4 `Rule Success` 与柱 5 `Check Point` 取接口 1 就地算）；两张表游标逐批加载、侧边抽屉就地展开动态列、Top 500 表头三态排序、两表 Export 展开全部 Locked / Called、每图下载为图片 |

> 分工原则：**需要跨块聚合 / 分母统计的交给后端**（比率分母、分档计数、17 列统计、Top 500 排序）；**只依赖已加载数据的交互交给前端**（中图就地算、右图柱 4/5 就地算、表头排序、动态列展开、游标翻批）。

## 七、接口

### 7.0 接口总表与全局约定

**编号规则**：接口编号**从 1 开始连续**，1~4 为新增、5~9 为复用。

**服务归属**：新增接口（1 / 2 / 3 / 4）归属 `telemetry-hub`（前端调用加 `/telemetry-hub` 前缀）；复用接口（5 ~ 9）沿用模块1 / 模块5 既有路径，服务内路径以 `/api` 开头。后端实现以此为准，如有偏差同步本篇（§7.0）。

本功能共需 **9 个接口**：**新增 4 个**（1 / 2 / 3 / 4，后端需新建）+ **复用 5 个**（5 ~ 9，本功能只消费）。

**一、新增接口（4 个，后端需新建）**

**以下 URL / 方法 / Ro / Dto 命名与字段类型是前端按界面规格给出的「建议设计」，供后端参考；后端实现以此为准。** 服务内路径均以 `/api` 开头，前端调用加 `/telemetry-hub` 前缀（同模块1）。

| # | 用途 | 方法 / 服务内路径（建议） | 调用时机 | 详细规格 | 出处 |
|---|---|---|---|---|---|
| 1 | 上表查询（`Server Category + Rule Name` 聚合行，游标逐批 **100**）；**出参兼供中图就地计算** | `POST /api/v1/perf_report/server_rule/page` | 点 `Search` / 触底加载 | §7.1 | §2.5 / §4 / §3.3 |
| 2 | 左饼图聚合数据（全量按 `Total` 分 5 档，只吃搜索条件） | `POST /api/v1/perf_report/server_rule/cost_dist` | 点 `Search` 刷新；常显 | §7.2 | §3.2 / §3.5 |
| 3 | 右柱状柱 1~3 比例 + 柱 6 `Check Point(MES)`（后端算，吃搜索条件 + 选中行；柱 5 `Check Point` 前端取接口 1） | `POST /api/v1/perf_report/server_rule/cal_rate` | 选中行切换时刷新 | §7.3 | §3.4 / §3.5 |
| 4 | 下表 Top 500 查询（单 Rule 明细，游标逐批 **50**，共 500 条 / 10 批） | `POST /api/v1/perf_report/server_rule/top_500` | §5.2 情况 2 / 4、触底加载 | §7.4 | §5.2 / §5 |

**二、复用接口（5 个，本功能只消费，不另立规格）**

| # | 用途 | 方法 / 服务内路径 | 来源 | 出处 |
|---|---|---|---|---|
| 5 | Environment / Server Category / Rule Result 下拉候选 | `GET /api/v1/sys_misc/env/list`<br>`GET /api/v1/sys_misc/server_category/list`<br>`GET /api/v1/sys_misc/rule_result/list` | 模块5 System Misc | §2.4 |
| 6 | Lock Object / Call Sys 动态列候选 | `GET /api/v1/sys_misc/lock_object/list`<br>`GET /api/v1/sys_misc/call_sys/list` | 模块5 System Misc | §4.3 |
| 7 | `Rule Log` → 弹窗日志行（游标逐批 500） | `GET /api/v1/rule_info/detail` | 模块1接口 9 | §5.5 |
| 8 | `Full Log` → 块级完整日志（`.zip`） | `POST /api/v1/rule_info/full_log/download` | 模块1接口 11 | §5.5 |
| 9 | `Hang Info` 弹窗 → Hang 明细（块内全部、不分页、按 `startTime` 升序） | `GET /api/v1/rule_info/hang_list` | 模块1接口 10 | §5.6 |

> 复用接口的**出入参沿用模块1 / 模块5 权威定义**，本篇不复刻；上表 URL 为服务内路径，前端调用加 `/telemetry-hub` 前缀。接口 7 / 9 入参的 `blockId` / `startTime` 取自本篇接口 1 / 4 出参的同名字段（块文档 `_id` 与块首行时间）。

> 接口 9（Hang Info 弹窗）与模块1接口 10 同源。接口 7 / 8 / 9 均**不单独设权限点**（§1.1）。

**全局约定**（引用既有后端设计，本篇不另立）

| 项 | 约定 | 来源 |
|---|---|---|
| 时间格式 | 入参 `startTime` / `endTime` 一律 `yyyyMMddHHmmss`（14 位）；缺秒补 `00` | 本篇 §2.3 |
| 游标翻页 | 表 1 / 4 均 `cursor` 逐批取（非页码），**上表每批 100、下表每批 50**，`cursor` 空串 = 第一批 / 取完 | 本篇 §4.4 |
| 就地展开 | 侧边抽屉勾选后不重查接口 —— 接口 1 / 4 出参须带每行 Locked / Called 明细 | 本篇 §4.3 |
| 响应外壳 | REST 统一走 `code` / `success` / `errMsg` / `data` / `txId` | 模块6/05 §1.4 |
| 对象命名 | 入参 `Ro`、出参 `Dto` | 模块6/05 §1.6 |

### 7.0.1 本功能消费的 System Misc 配置（Inline 达成率）

本功能自用的三项配置登记于此；落库走 System Misc 既有 `FvMisc` 表与 §2.2 校验。接口 1 / 接口 3 查询时**直接按 `item` 读**：取 `value`，空回落 `defaultValue`（模块5/02 §4.4 取数规则 1~3）。

| 配置项名（`item`） | `valueType` | 形态 | 示例值 | 用途 |
|---|---|---|---|---|
| `InlineRuleNames` | `Json` | ① `List<string>` | `["JOBPREPRULE","EAPReqJobInEx"]` | 属于 Inline 的 Rule Name 清单（大小写敏感，须与块 `RULENAME` 逐字一致） |
| `InlineCostCheckPoint` | `Float` | 标量（秒） | `2.5` | Inline Rules 的耗时最大检查点（秒） |
| `OfflineCostCheckPoint` | `Float` | 标量（秒） | `5.0` | 非 Inline Rules 的耗时最大检查点（秒） |

**取数 / 单位**：`value` 空 ⇒ 回落 `defaultValue`，Float 按数字解析；两个检查点都是**秒**，与耗时（毫秒存）比对前统一到秒。**缺省口径**：检查点配置取不到（`value` / `defaultValue` 均空或解析失败）⇒ **该项按「达标」处理**（该组达成数计为全部，达成率 = 1）。`InlineRuleNames` 取不到 ⇒ 视为空清单，全按非 Inline。

> 两个检查点 `item` 名均为大写 `P`（`InlineCostCheckPoint` / `OfflineCostCheckPoint`），落库与代码读取逐字匹配。

### 7.1 接口 1 · `server_rule/page`（上表查询，游标逐批）

**URL / 方法**：`POST /api/v1/perf_report/server_rule/page`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Search`（`cursor` 空）/ 上表触底加载更多。

**入参**（`QueryMESServerRulePerRo`，条件字段平铺顶层）

| 字段 | 类型 | 必填 | 比对字段（块索引） | 说明 |
|---|---|---|---|---|
| `cursor` | string | 否 | — | **首次为空串**（点 `Search`）；其后把上一次返回的 `cursor` 原样回传（前端不解析）；**每批 100 条** |
| `startTime` / `endTime` | string | 是 | `START_TIME`（range 闭区间） | `yyyyMMddHHmmss`（缺秒补 `00`）；跨度 ≤ 30 天 |
| `environment` | string | 是 | `ENV`（term） | Environment |
| `serverCategory` | string | 否 | `SERVER_CATEGORY`（term） | Server Category |
| `ruleResult` | string | 否 | `RULE_RESULT`（term） | Rule Result |

```json
{
  "cursor": "",
  "startTime": "20260922154300",
  "endTime": "20260922164300",
  "environment": "PIRUN",
  "serverCategory": "FAB",
  "ruleResult": "PASS"
}
```

**出参**：全局响应包 `data` = `MESServerRulePerDto` 集合：`contents[]` + `cursor`（下次加载游标，空 = 加载完毕）

`contents[]` 元素 `MESServerRulePerDto`（一行 = 一个 `Server Category + Rule Name` 聚合）：

| 出参字段 | 类型 | 列表列 | 来源 / 算法（块文档） | 说明 |
|---|---|---|---|---|
| `serverCategory` | string | Server Category | 聚合键 `SERVER_CATEGORY` | — |
| `ruleName` | string | Rule Name | 聚合键 `RULENAME` | — |
| `count` | int | Count | 组内块文档条数 | 请求总数 |
| `successCount` | int | Success CNT | 组内 `RULE_RESULT ≠ CANCELRULE` 条数 | 成功数 |
| `failedCount` | int | Failed CNT | 组内 `RULE_RESULT = CANCELRULE` 条数 | 失败数 |
| `max` | number | Max | `max(xi)` | 毫秒存 / 秒显（÷1000，同模块1） |
| `p98` / `p95` / `p90` | number | P98 / P95 / P90 | 耗时**降序**排列，取最慢 (100−P)% 的**边界条实际值**：条数 k=⌊N×(100−P)%⌋（不整除**舍去小数**），取第 k 条（不插值）；**k=0 时取第 1 条**（退化为 Max） | 毫秒存 / 秒显；算法见本节「逻辑」 |
| `min` | number | Min | `min(xi)` | 毫秒存 / 秒显 |
| `total` | number | Total | `Σxi` | 毫秒存 / 秒显；**左饼图分档与中图换算的基准** |
| `average` | number | Average | `total ÷ count` | 毫秒存 / 秒显 |
| `stdev` | number | STDEV | 总体标准差 `√(Σ(xi−average)²÷count)` | 毫秒存 / 秒显；算法见本节「逻辑」 |
| `totalLocked` | number | Total Locked | 组内锁耗时合计 | 毫秒存 / 秒显 |
| `totalCalled` | number | Total Called | 组内 call 外部系统耗时合计 | 毫秒存 / 秒显 |
| `inline` | boolean | Inline（列 3） | 该行 `ruleName` ∈ System Misc `InlineRuleNames` | `true` = Inline Rule，`false` = 非 Inline |
| `checkpoint` | number | Check Point（列 4） | 达成条数 ÷ 该行 `count` | Inline / 非 Inline 达成率（0~1），**显示为百分比**（×100 带 `%`）；检查点分别取 `InlineCostCheckPoint` / `OfflineCostCheckPoint`（秒）；算法见本节「逻辑」 |
| `costBreakDown[]` | object[] | 动态耗时列（§4.3） | 按 `item` + `group` 分组求和 | `{item, group, summary}`，`item` = `LOCK`/`CALL`、`group` = 对象/子系统、`summary` = 该组耗时之和；供侧边抽屉就地展开 + 中图取各 Locked 对象（同模块1接口7 `COST_BREAKDOWN`） |
| `blockId` / `startTime` | string | — | 块 `_id` / 块首行时间 | **不出列**；块定位键，供接口 7 / 9 复用（仅明细出参需要，聚合行可不含） |

> **中图（§3.3）就地计算**：取选中行的 `total` / `totalLocked` / `totalCalled` + `costBreakDown[]` 中 `item=LOCK` 的各项，按 §3.3 字段换算（MES 自身 = Total − Locked − Called），**不另调接口**。

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "contents": [
      {
        "serverCategory": "FAB",
        "ruleName": "JOBPREPRULE",
        "inline": true,
        "checkpoint": 0.94,
        "count": 100,
        "successCount": 96,
        "failedCount": 4,
        "max": 3.2,
        "p98": 2.9,
        "p95": 2.4,
        "p90": 2.0,
        "min": 0.4,
        "total": 13.0,
        "average": 1.3,
        "stdev": 0.6,
        "totalLocked": 4.5,
        "totalCalled": 3.0,
        "costBreakDown": [
          { "item": "LOCK", "group": "EQP", "summary": 3.0 },
          { "item": "LOCK", "group": "LOT", "summary": 1.5 },
          { "item": "CALL", "group": "MCS", "summary": 3.0 }
        ]
      }
    ],
    "cursor": "eyJzb3J0IjpbMTc5MDA4NzM4MDEyMywiRkFCLUpPQlBSRVBSVUxFIrr=="
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**（权威口径；步骤名为本篇表述，最终以接口实现为准）

0. **读 System Misc 配置**：查库读取 `InlineRuleNames`（Json / `List<string>`）、`InlineCostCheckPoint`（Float / 秒）、`OfflineCostCheckPoint`（Float / 秒）；`value` 空回落 `defaultValue`（§7.0.1）。三项供第 5 步算 `inline` / `checkpoint`。
1. **定块索引**：先用入参 `startTime` / `endTime` **限定块文档的索引**（按时间缩小索引范围）。
2. **过滤块文档**：在索引内逐项过滤——块的 `START_TIME` ↔ 时间范围（`range` 闭区间），`ENV` ↔ `environment`、`SERVER_CATEGORY` ↔ `serverCategory`、`RULE_RESULT` ↔ `ruleResult`（均 `term`）。
3. **聚合**：把过滤后的块按 **`serverCategory + ruleName`** 分组，一行 = 一组。
4. **排序与游标**：聚合结果按 `serverCategory + ruleName` 排序，**每批取 100 个聚合行**；**入参 `cursor` 为空 = 首批**，此时传给聚合 TXN 的 `search_after` 传空；后续批次把 `cursor` 原样作为 `search_after` 回传（前端不解析）。
5. **逐组计算并组装出参**：对每组按 `xi`（组内每条块文档的耗时）算出全部 17 列：

| 指标 | 算法 |
|---|---|
| `count` | 组内块文档条数 |
| `failedCount` | `RULE_RESULT = CANCELRULE` 的条数 |
| `successCount` | 组内其余条数（非 `CANCELRULE`） |
| `max` | 组内 `max(xi)` |
| `p98` / `p95` / `p90` | 组内各条耗时**降序排序**，取最慢 2% / 5% / 10% 的**边界那一条**的实际耗时值（**不插值，取哪条就输出哪条的原值**）。条数 `k = ⌊N×比例⌋`，**不整除时舍去小数（floor）**；**`k=0` 兜底取第 1 条**（样本太少时退化为 Max）。例 N=501、2%=10.02 → k=10，取第 10 条、耗时 2.11，则 P98 = 2.11 |
| `min` | 组内 `min(xi)` |
| `total` | 组内全部耗时之和 `Σxi` |
| `average` | `total ÷ count` |
| `stdev` | **总体标准差** `√( Σ(xi − average)² ÷ count )`（「差平方和 ÷ count 开根号」；若后端按样本标准差 `÷(count−1)` 需对齐） |
| `totalLocked` | 组内**锁**耗时合计 |
| `totalCalled` | 组内 **call 外部系统**耗时合计 |
| `inline` | 该行 `ruleName` ∈ `InlineRuleNames` ⇒ `true`，否则 `false`（大小写敏感、逐字匹配） |
| `checkpoint` | 见下方「Inline 达成率」：Inline 行按 `InlineCostCheckPoint`、非 Inline 行按 `OfflineCostCheckPoint` 判达成，`checkpoint` = 达成条数 ÷ 该行 `count` |
| `costBreakDown[]` | 按 `item` + `group` 分组求和：`item` ∈ {`LOCK`, `CALL`}，`group` = 锁对象 / 外部子系统，`summary` = 该组耗时之和 |

**Inline 达成率（`inline` / `checkpoint`，第 0 步配置 + 第 3 步分组）**：

1. **判 Inline**：取该聚合行的 `RULENAME`，逐字匹配 `InlineRuleNames`——命中 ⇒ `inline = true`（Inline Rule），否则 `false`（非 Inline）。
2. **选检查点**：`inline=true` 用 `InlineCostCheckPoint`（秒）；`inline=false` 用 `OfflineCostCheckPoint`（秒）。
3. **逐条判达成**：对该组内每条块文档，取其耗时 `TOTAL_COST_MS` ÷ 1000 转成秒，与检查点比较——**`≤` 检查点 = 达成**，`>` = 未达成；统计达成条数 `achieved`。**检查点缺省时该项按达标算**（`achieved = count`，见 §7.0.1）。
4. **算达成率**：`checkpoint = achieved ÷ count`（该行总条数）。两字段作为 **Inline / Check Point 两列出参**（§4.2 列 3 / 4，Count 之前）；Check Point 展示时 ×100 带 `%`。

> 比对方式（`term` / `range`）由聚合 TXN 按字段类型落地，本篇只列「入参 ↔ 块文档字段」对应关系；`environment` 为必填、其余三项选填，空 = 不过滤。
> **游标序列化**：前端只见 `cursor` 字符串、不解析；后端出参时把 TXN 的游标序列化为字符串写入 `data.cursor`，回传时反序列化为 `search_after` 交给聚合 TXN。首批（点 `Search`）`cursor` 为空串。
> **`CANCELRULE` 口径**：沿用块文档 `RULE_RESULT` 原值；失败数按此值计，其余计成功，与下拉筛选的 `Rule Result`（§2.4）独立——下拉选中时进聚合的块全为该类，Success / Fail 单边是预期（§2.4）。
> **单位**：耗时列毫秒存 / 秒显（÷1000，同模块1）；列义 / 分位 / STDEV 算法见本节第 5 步。

### 7.2 接口 2 · `server_rule/cost_dist`（左饼图数据）

**URL / 方法**：`POST /api/v1/perf_report/server_rule/cost_dist`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Search` 时刷新；与接口 1 并行、**不依赖选中行**。

**入参**（`QueryMESServerRuleCostDistRo`，条件字段平铺顶层）

| 字段 | 类型 | 必填 | 比对字段（块索引） | 说明 |
|---|---|---|---|---|
| `startTime` / `endTime` | string | 是 | `START_TIME`（range 闭区间） | `yyyyMMddHHmmss`（缺秒补 `00`）；跨度 ≤ 30 天；时间卡块 `START_TIME` |
| `environment` | string | 是 | `ENV`（term） | Environment（§2.2 必填） |
| `serverCategory` | string | 否 | `SERVER_CATEGORY`（term） | Server Category |
| `ruleResult` | string | 否 | `RULE_RESULT`（term） | Rule Result |

```json
{
  "startTime": "20260922154300",
  "endTime": "20260922164300",
  "environment": "PIRUN",
  "serverCategory": "FAB",
  "ruleResult": ""
}
```

**出参**：全局响应包 `data` = `MESServerCostDistDto`

| 出参字段 | 类型 | 列表列 | 来源 / 算法（块文档） | 说明 |
|---|---|---|---|---|
| `buckets[]` | object[] | 左饼图 5 档（§3.2） | 对过滤后块文档按 `Total` 分档计数 | 元素 `{ bucket, count }`：`bucket` 取值 `LE_1` / `GT_1_LE_3` / `GT_3_LE_10` / `GT_10_LE_60` / `GT_60`（秒）；`count` 该档条数 |
| `totalCount` | int | — | 各档 `count` 之和 `Σcount` | 全部条数 |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "buckets": [
      { "bucket": "LE_1", "count": 40 },
      { "bucket": "GT_1_LE_3", "count": 30 },
      { "bucket": "GT_3_LE_10", "count": 20 },
      { "bucket": "GT_10_LE_60", "count": 8 },
      { "bucket": "GT_60", "count": 2 }
    ],
    "totalCount": 100
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**（前端按 §3.2 / §7.1 口径反推；后端实现以本篇为准）

1. **定块索引**：先用入参 `startTime` / `endTime` **限定块文档的索引**（按时间缩小索引范围）。
2. **过滤块文档**：在索引内逐项过滤——块的 `START_TIME` ↔ 时间范围（`range` 闭区间），`ENV` ↔ `environment`、`SERVER_CATEGORY` ↔ `serverCategory`、`RULE_RESULT` ↔ `ruleResult`（均 `term`）；选填项空 = 不过滤。
3. **分档统计**：对过滤后的块文档按每条的 `Total`（块 `TOTAL_COST_MS`，§3.2）落入 5 档（≤1s / 1-3s / 3-10s / 10-60s / >60s），累加各档 `count`。
4. **组装出参**：`buckets[]` + `totalCount`（= 各档 `count` 之和）。

> **比对方式**（`term` / `range`）由聚合 TXN 按字段类型落地，本篇只列「入参 ↔ 块文档字段」对应关系；`environment` 必填、其余选填，空 = 不过滤。
> **占比口径**：按条数占比，各档 `count` ÷ `totalCount`；出参各档 `count` 已支持。
> **调用**：与接口 1 并行、只吃搜索条件、**不带选中行 / 无 `cursor`**（§3.5）。
> **Ro / Dto / 路径与字段**以本篇为准。

### 7.3 接口 3 · `server_rule/cal_rate`（右柱状：前 3 条比例 + Check Point(MES)）

**URL / 方法**：`POST /api/v1/perf_report/server_rule/cal_rate`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：上表选中行时调用；选中行切换触发刷新。

**入参**（`QueryMESServerRuleCalRateRo`，搜索条件 + 选中行标识，字段平铺顶层）

| 字段 | 类型 | 必填 | 比对字段（块索引） | 说明 |
|---|---|---|---|---|
| `startTime` / `endTime` | string | 是 | `START_TIME`（range 闭区间） | 同接口 2；跨度 ≤ 30 天 |
| `environment` | string | 是 | `ENV`（term） | 同接口 2 |
| `serverCategory` / `ruleResult` | string | 否 | `SERVER_CATEGORY` / `RULE_RESULT`（term） | 同接口 2（搜索条件） |
| `selectedServerCategory` | string | 是 | `SERVER_CATEGORY`（term，分子 + 分母限定） | 选中行的 Server Category（分子按 `serverCategory + ruleName` 聚合键定位选中行，分母按此 CAT 限定块文档） |
| `selectedRuleName` | string | 是 | `RULENAME`（term，分子限定） | 选中行的 Rule Name（与 `selectedServerCategory` 共同构成聚合键，唯一定位选中行） |

```json
{
  "startTime": "20260922154300",
  "endTime": "20260922164300",
  "environment": "PIRUN",
  "serverCategory": "FAB",
  "ruleResult": "",
  "selectedServerCategory": "FAB",
  "selectedRuleName": "JOBPREPRULE"
}
```

**出参**：全局响应包 `data` = `MESServerRuleCalRateDto`（**后端算好的 4 条比例**，均为 0~1 小数，前端 ×100 显示百分比）

| 出参字段 | 类型 | 列表列 | 来源 / 算法（块文档） | 说明 |
|---|---|---|---|---|
| `countRate` | number | `{CAT} Count Rate`（柱 1） | 选中行 `count` ÷ 过滤出的相同 Server Category 块文档数 | 0~1，后端算 |
| `costRate` | number | `{CAT} Cost Rate`（柱 2） | 选中行 `total` ÷ 相同 Server Category 块文档总耗时 | 0~1，后端算 |
| `mesCostRate` | number | `{CAT} Cost Rate(MES)`（柱 3） | 选中行 MES 逻辑耗时（除 Called）÷ 相同 Server Category 块文档总 MES 逻辑耗时 | 0~1，后端算 |
| `checkPointMes` | number | `Check Point(MES)`（柱 6） | 选中行组内逐条用 **MES 耗时**（`TOTAL_COST_MS − 该块 Called 耗时`）与检查点比，`≤` 记达成；达成数 ÷ 选中行 `count` | 0~1，后端算；检查点取不到按达标（=1）；柱 5 `Check Point` 前端直接取接口 1 `checkpoint`，不在本接口 |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "countRate": 0.2,
    "costRate": 0.072,
    "mesCostRate": 0.091,
    "checkPointMes": 0.88
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**（按 §3.4 口径反推；后端实现以本篇为准）

0. **读 System Misc 配置**：读取 `InlineRuleNames` / `InlineCostCheckPoint` / `OfflineCostCheckPoint`（§7.0.1），供第 6 步算 `checkPointMes`。
1. **定块索引**：先用 `startTime` / `endTime` **限定块文档的索引**。
2. **过滤块文档**：`START_TIME` ↔ 时间范围（`range`），`ENV` / `SERVER_CATEGORY` / `RULE_RESULT` ↔ 搜索条件（`term`）；选填项空 = 不过滤。得「搜索结果块集合」。
3. **算分母**：在搜索结果块集合内按 `SERVER_CATEGORY = selectedServerCategory` 限定（§3.4「过滤出的相同 Server Category 块文档」），统计：块条数 `N`、总耗时 `Σtotal`、总 MES 逻辑耗时 `Σ(total − totalCalled)`。
4. **算分子**：按聚合键 **`SERVER_CATEGORY = selectedServerCategory` + `RULENAME = selectedRuleName`** 联合定位选中行（同一 Rule Name 可能落在多个 CAT，故必须带 CAT），从聚合出参（接口 1）取该行的 `count` / `total` / `mesCost`（= `total − totalCalled`）。
5. **算前三条比例**：`countRate = 选中行 count ÷ N`；`costRate = 选中行 total ÷ Σtotal`；`mesCostRate = 选中行 mesCost ÷ Σ(total − totalCalled)`；均为 0~1。
6. **算 `checkPointMes`（柱 6）**：
   1. **判 Inline**：`selectedRuleName` ∈ `InlineRuleNames` ⇒ Inline，选 `InlineCostCheckPoint`，否则选 `OfflineCostCheckPoint`（逐字匹配，§7.0.1）。
   2. **逐条判达成**：在选中行的块集合内（`SERVER_CATEGORY = selectedServerCategory` + `RULENAME = selectedRuleName` + 搜索条件），对每条块取 **MES 耗时 = 块 `TOTAL_COST_MS − `该块 Called 耗时**，`÷1000` 转秒后与检查点比——`≤` 记达成，统计 `achieved`。检查点取不到 ⇒ **按达标**（`achieved = 选中行 count`）。
   3. **算达成率**：`checkPointMes = achieved ÷ 选中行 count`（0~1）。

> **分母统一**为「过滤出的相同 Server Category 块文档」（搜索条件过滤后再按 `selectedServerCategory` 限定，§3.4）；**分子分母同 CAT**：分子取选中行（`selectedServerCategory` + `selectedRuleName` 聚合键定位），分母按同一 `selectedServerCategory` 限定块文档，口径一致。柱 1~3 的分母是「同 CAT 全量」，**柱 6 的分母是选中行自己的 count**（§3.4 ⑥），两者不同、不可混用。
> **第 4 条 `Rule Success`、第 5 条 `Check Point` 不在本接口**：前者前端用 `successCount ÷ count` 自算，后者前端直接取接口 1 选中行 `checkpoint`（§3.4 / §3.5）。
> **调用**：仅上表选中行时调用、切行触发刷新；未选中行时本接口不调（中 / 右图整块隐藏，§3.6）。
> **Ro / Dto / 路径与字段**以本篇为准。

### 7.4 接口 4 · `server_rule/top_500`（Top 500 明细查询，游标逐批）

**URL / 方法**：`POST /api/v1/perf_report/server_rule/top_500`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：§5.2 情况 2 / 4（已有有效 `Search` + 开关开时）查第一批；表触底加载更多。

**入参**（`QueryMESServerRulePerTop500Ro`，条件字段平铺顶层）

| 字段 | 类型 | 必填 | 比对字段（块索引） | 说明 |
|---|---|---|---|---|
| `cursor` | string | 否 | — | **首次为空串**（§5.2 情况 2 / 4）；其后把上一次返回的 `cursor` 原样回传（前端不解析）；**每批 50 条**，共 10 批取完 500 条 |
| `startTime` / `endTime` | string | 是 | `START_TIME`（range 闭区间） | `yyyyMMddHHmmss`（缺秒补 `00`）；跨度 ≤ 30 天 |
| `environment` | string | 是 | `ENV`（term） | Environment |
| `serverCategory` | string | 否 | `SERVER_CATEGORY`（term） | Server Category |
| `ruleResult` | string | 否 | `RULE_RESULT`（term） | Rule Result |
| `ruleName` | string | 否 | `RULENAME`（term，**精确**） | 卡片自带输入框；§5.3 情况 2 / 4 有值时带 |

```json
{
  "cursor": "",
  "startTime": "20260922154300",
  "endTime": "20260922164300",
  "environment": "PIRUN",
  "serverCategory": "FAB",
  "ruleResult": "",
  "ruleName": "JOBPREPRULE"
}
```

**出参**：全局响应包 `data` = `MESServerRulePerTop500Dto` 集合：`contents[]` + `cursor`（下次加载游标，空 = 加载完毕）

`contents[]` 元素 `MESServerRulePerTop500Dto`（一行 = 一个耗时 Top 块文档）：

| 出参字段 | 类型 | 列表列 | 来源 / 算法（块文档） | 说明 |
|---|---|---|---|---|
| `startTime` / `endTime` | string | Start Time / End Time | 块 `START_TIME` / `END_TIME` | `yyyyMMddHHmmss` |
| `serverId` | string | Server ID | 块 `SERVER_ID` | — |
| `ruleName` | string | Rule Name | 块 `RULENAME` | — |
| `costTime` | number | Cost Time | 块 `TOTAL_COST_MS` | 毫秒存 / 秒显 |
| `mesCostTime` | number | MES Cost Time | `Total − Locked − Called`（§3.3） | 秒（毫秒存 / 秒显） |
| `totalLocked` / `totalCalled` | number | Total Locked / Total Called | 块内 `LOCK` / `CALL` 耗时合计 | 毫秒存 / 秒显 |
| `hangCount` | int | Hang Info | `HANG_LIST` 长度 | >0 可点弹窗（明细走接口 9），列表不带本体 |
| `ruleResult` | string | Rule Result | 块 `RULE_RESULT` | — |
| `hostIp` | string | Host IP | 块 `HOSTIP` | 全局栏位名 |
| `tid` | string | TID | 块 `TID` | — |
| `blockId` / `startLineId` | string | — | 块 `_id` / 块首行时间 | **不出列**；接口 7 / 9 入参来源 |
| `costBreakDown[]` | object[] | 动态耗时列（§4.3） | 按 `item` + `group` 分组求和 | `{item, group, summary}`；供侧边抽屉就地展开（同接口 1） |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "contents": [
      {
        "startTime": "20260922154300",
        "endTime": "20260922154302",
        "serverId": "FABsrv.2",
        "ruleName": "JOBPREPRULE",
        "costTime": 3.2,
        "mesCostTime": 1.6,
        "totalLocked": 1.0,
        "totalCalled": 0.6,
        "hangCount": 0,
        "ruleResult": "PASS",
        "hostIp": "10.18.100.1",
        "tid": "EAPReqJobInEx",
        "blockId": "PROD_10.18.100.1_FABsrv.2_..._20260922154300123",
        "costBreakDown": [
          { "item": "LOCK", "group": "EQP", "summary": 1.0 },
          { "item": "CALL", "group": "MCS", "summary": 0.6 }
        ]
      }
    ],
    "cursor": "eyJzb3J0IjpbMTc5MDA4NzM4MDEyMywiRkFCL...=="
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**（按 §5 口径反推；后端实现以本篇为准）

1. **定块索引**：先用入参 `startTime` / `endTime` **限定块文档的索引**。
2. **过滤块文档**：在索引内逐项过滤——`START_TIME` ↔ 时间范围（`range` 闭区间），`ENV` ↔ `environment`、`SERVER_CATEGORY` ↔ `serverCategory`、`RULE_RESULT` ↔ `ruleResult`、`RULENAME` ↔ `ruleName`（精确，`term`）；选填项空 = 不过滤。
3. **排序取 Top**：剩余块文档按 `costTime`（块 `TOTAL_COST_MS`）**降序**排列，取前 500 条。
4. **排序与游标**：取前 500 后按 `search_after` **逐批取，每批 50 条**（共 10 批取完，第 10 批返回 `cursor` 空串）——入参 `cursor` 为空 = 首批；后续批次把 `cursor` 原样作为 `search_after` 回传（前端不解析）。
5. **组装出参**：每条块映射为 12 列 + `blockId` / `startLineId` + `costBreakDown[]`（按 `item` + `group` 分组求和）。

> **比对方式**（`term` / `range`）由聚合 TXN 按字段类型落地，本篇只列「入参 ↔ 块文档字段」对应关系；`ruleName` 精确匹配，`environment` 必填、其余选填，空 = 不过滤。
> **游标序列化**：前端只见 `cursor` 字符串、不解析；后端出参时把 TXN 游标序列化为字符串写入 `data.cursor`，回传时反序列化为 `search_after`。首批 `cursor` 为空串。
> **排序**：后端按 `costTime` 降序返回 Top 500；前端表头排序只排已加载行（§5.7），不体现在接口；两表 Export 展开全部 Locked / Called（§4.6）。
> **Ro / Dto / 路径与字段**以本篇为准。
