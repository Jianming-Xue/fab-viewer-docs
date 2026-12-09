# 功能 1 · MES Rule 信息检索

| 项 | 内容 |
|---|---|
| 模块 | 模块 1 · 日志检索与分析 |
| 使用者 | IT 运维 |
| 状态 | **已冻结** |

**入口**：**`rule-searching` 模块 → 一级菜单 `Searching` → 本页 `MES Rule Info`**（与功能 2 / 3 同属这一级菜单，为其下三个菜单之一）；权限＝**功能级（到本菜单）+ 两个下载动作**（`DownloadRawLog` / `DownloadAllLog`），见 §1.1。

> 字段与取值一律以 `04-后台链路与数据模型.md` 为准；本文只记「哪个条件触发」。

---

## 一、功能定位

| 项 | 内容 |
|---|---|
| 干什么 | 按条件从**已落成的 MES 块日志**中检索 Rule 信息，回显成列表，供用户查看 |
| 页面布局 | 自上而下三段：**上＝搜索区**、**中＝结果列表**、**下＝针对列表中选中行的操作按钮** |
| 对象口径 | 检索时**不区分块类型**，Rule / Txn 两类块都返回；靠列表的 `Request Type` 列区分 |

### 1.1 菜单位置与权限

| 项 | 内容 |
|---|---|
| 挂载位置 | **`rule-searching`** 模块下 |
| 一级菜单 | **`Searching`**（功能 1 / 2 / 3 都是这一级菜单下的菜单） |
| 本页 | **`MES Rule Info`**（与功能 2 / 3 并列，为其下三个菜单之一） |
| 权限方式 | **功能级（到本菜单）+ 两个下载动作权限点**（`DownloadRawLog` / `DownloadAllLog`），见下表 |

**权限点**

| # | 权限点 | 标识 | 限制行为 |
|---|---|---|---|
| 1 | **功能级（菜单）** | — | 一级菜单 `Searching` / 本页 `MES Rule Info` 入口；有菜单权限才可进入、使用本页 |
| 2 | **「Raw Log 下载」** | `DownloadRawLog` | 控制列表下方 `Raw Log` 按钮；有权限可下载原始日志 `.zip`、无权限禁止（按钮禁用） |
| 3 | **「弹窗全量下载」** | `DownloadAllLog` | 控制 `Rule Info Detail` 弹窗底部「全量下载」按钮；有权限可下载块级 `.log`、无权限禁止（按钮不出现） |

读类（检索 / 列表 / `Rule Log` 弹窗 / `Export` / `Hang` 明细 / 列设置）不单独设权限，进入本菜单即可使用。

---

## 二、搜索区

### 2.1 构成与排布

- 共 **16 个过滤条件 + 1 个排序开关**
- **平铺区 12 项，每行 5 个**（开始时间与结束时间各占一格，合计 2 格）→ 排成 5 / 5 / 2
- **折叠区 4 项，默认收起**，由一个**折叠开关**控制显隐
- 折叠开关与 `Search` / `重置` 按钮**跟在栅格后面**

平铺区**行内顺序**（同 §2.2 的编号）：

| 行 | 条件 |
|---|---|
| 1 | Environment、Server Category、Server Number、开始时间、结束时间 |
| 2 | Rule Name、TID、EQP、Carrier、Lot |
| 3 | Min Cost Time、Max Cost Time |

### 2.2 平铺区条件（12 项）

| # | 控件 | 必填 | 取值来源 | 过滤块文档字段 | 匹配方式 | 不填 / 不选 |
|---|---|---|---|---|---|---|
| 1 | Environment | 否 | 进页面调 `GET /telemetry-hub/api/v1/sys_misc/env/list`（Misc，本篇只消费） | `ENV` | 等值 | 不过滤 |
| 2 | Server Category | 否 | 进页面调 `GET /telemetry-hub/api/v1/sys_misc/server_category/list`（Misc，本篇只消费） | `SERVER_CATEGORY` | 等值 | 不过滤 |
| 3 | Server Number | 否 | 手输，英文逗号分隔多值 | `SERVER_ID` | 与 Category 拼成 `SERVER_ID` 后等值，多值为或关系 | 不过滤 |
| 4 | 开始时间 | **是** | 时间选择器，精确到分钟 | `START_TIME` | 区间下界 | — |
| 5 | 结束时间 | **是** | 时间选择器，精确到分钟 | `START_TIME` | 区间上界 | — |
| 6 | Rule Name | 否 | 手输 | `RULENAME` | 精确比对，不支持模糊 | 不过滤 |
| 7 | TID | 否 | 手输，单项值 | `TID`（keyword，可多值） | 精确比对，命中任一即算 | 不过滤 |
| 8 | EQP | 否 | 手输 | `EQPID`（可多值） | `ABC` 精确；`ABC*` 前缀；命中任一即算 | 不过滤 |
| 9 | Carrier | 否 | 手输 | `CARRIERID`（可多值） | 同 EQP | 不过滤 |
| 10 | Lot | 否 | 手输 | `LOTID`（可多值） | 同 EQP | 不过滤 |
| 11 | Min Cost Time | **是** | 手输，默认 `0` | `TOTAL_COST_MS` | 区间下界（秒 × 1000） | — |
| 12 | Max Cost Time | **是** | 手输，默认 `999` | `TOTAL_COST_MS` | 区间上界（秒 × 1000） | — |

**Server Number 细则**

- 每个 Number 限定 **1 ~ 1000 的正整数**
- 拼接：`Category` + `srv` + `.` + `Number` → 如 `FAB` + `1` = `FABsrv.1`；填 `1,2` 命中任一即算
- 校验**只在点 `Search` 那一刻**：按英文逗号分隔 → 每段 `trim` → 逐段验 1 ~ 1000 正整数 → **去重** → 英文逗号拼回发出
- 空段（`1,` / `1,,2`）与全角逗号（`1，2`）判非法 → 拦住，不发请求
- 依赖：Category 为空 → 本框**禁用**；Category 清空 → 本框值清空；Category 有值 → 本框可空
- Category 从「有值」改成「另一个值」→ 本框**保留原值**

**EQP / Carrier / Lot 星号规则**

| 输入 | 行为 |
|---|---|
| `ABC` | 精确匹配 |
| `ABC*` | 前缀匹配（值以 `ABC` 开头） |
| `*` / `*ABC` / `AB*C` / `ABC**` | 判非法 → 拦住，不发请求 |
| 空 | 不过滤 |

上述三框规则一致：块侧字段为多值时，命中其中任一即算。

**校验时机**：同时间控件 —— **输入时即时校验**（错误文案）；点 `Search` 时被拦住、不发请求。

**时间细则**

- 过滤：`开始时间 ≤ START_TIME ≤ 结束时间`（闭区间）
- 初始值：结束时间 = 当前时刻；开始时间 = 当前时刻 − 1 小时
- 校验：任一值变化后**即时**校验
  - 规则 1：`开始时间 ≤ 结束时间`（同分钟判**合法**）
  - 规则 2：两者差值 **≤ 1 天**
- 清空开始时间 → 自动补为「结束时间 − 1 小时」
- 清空结束时间 → 自动补为「开始时间 + 1 小时」

**Min / Max Cost Time 细则**

- 单位**秒**；**入参原样传秒**（`minRuleCost` / `maxRuleCost`，不做 ×1000 换算，换算由后端做）
- 值域 `0 ~ 99999.99`（原上限 999.99 会把运行超 16.6 分钟的慢块 —— 静默封口、Endless、反复 REOPEN 那批 —— 永远卡在检索之外，与「找慢」的定位冲突），小数点后最多 2 位
- 过滤：`Min ≤ TOTAL_COST_MS ≤ Max`（后端把秒换算成毫秒后与 `TOTAL_COST_MS` 比）
- 校验**即时**；`Min > Max` 判不合法
- 清空：Min 自动补 `0`，Max 自动补 `999`

**本功能不含的条件**：`Inner Rule Name`、`PORTID`。

### 2.3 折叠区条件（4 项，默认收起）

| 控件 | 必填 | 取值来源 | 过滤块文档字段 | 匹配方式 | 不填 / 不选 |
|---|---|---|---|---|---|
| Host IP | 否 | 进页面调 `GET /telemetry-hub/api/v1/sys_misc/ipaddress/list`（Misc，本篇只消费；**不带参**）；Environment 选值后再调一次，带参数 `environment` | `HOSTIP` | 等值 | 不过滤 |
| User ID | 否 | 手输，**单项值** | `USERID`（keyword，可多值） | 精确比对，命中任一即算；`*` 当普通字符 | 不过滤 |
| Error Code | 否 | 手输，**单项值** | `ERR_CODE`（多值） | 命中其中任一即算；**不做模糊** | 不过滤 |
| Rule Result | 否 | 进页面调 `GET /telemetry-hub/api/v1/sys_misc/rule_result/list`（Misc，本篇只消费） | `RULE_RESULT` | 等值 | 不过滤 |

Host IP 虽默认收起，**进页面照旧调候选接口**；Environment 变了仍要重取候选并清空已选值。

### 2.4 排序开关

| 项 | 口径 |
|---|---|
| 控件 | Desc Time 开关，在栅格里占一格 |
| 默认 | **关闭** |
| 关闭 | 按块文档 `START_TIME` **正序**（旧 → 新） |
| 打开 | 按 `START_TIME` **倒排**（新 → 旧） |
| 作用范围 | 只影响排序，不影响过滤 |

### 2.5 按钮

| 按钮 | 行为 |
|---|---|
| Search | 调 `POST /telemetry-hub/api/v1/rule_info/page`，查**第 1 页**；调接口前对全部条件做前置校验，不合法不发请求 |
| 重置 | 条件区全部恢复进页面时的默认值；结果列表**清空**回到未查询态；**不自动查询** |

「重置」后各控件的取值：Environment / Host IP / Server Category / Server Number 清空；Rule Name / Rule Result / Error Code / TID / EQP / Carrier / Lot / User ID 清空；开始时间 = 当前时刻 − 1 小时；结束时间 = 当前时刻；Min / Max Cost Time = `0` / `999`；Desc Time 开关 = 关闭。

### 2.6 折叠开关

| 项 | 口径 |
|---|---|
| 控制对象 | Host IP、User ID、Error Code、Rule Result 共 4 项 |
| 默认 | 收起 |
| 位置 | 条件区末尾，与 `Search` / `重置` 同一行 |
| 状态记忆 | **记住上次状态**（存浏览器本地） |
| 收起时 | **这 4 项已填的值一并清空**（等于不限制） |
| 清空时机 | **点收起那一刻立即清**（不等点 `Search`）；重新展开看到的是空输入 |

### 2.7 联动汇总

| 触发 | 动作 |
|---|---|
| Environment 值变（选上 / 改选 / 取消） | 重取 Host IP 候选；**清空已选 Host IP** |
| Server Category 为空 | Server Number 禁用 |
| Server Category 清空 | Server Number 一并清空 |
| Server Category 改选 | Server Number **保留原值** |
| 清空开始时间 | 自动补为「结束时间 − 1 小时」 |
| 清空结束时间 | 自动补为「开始时间 + 1 小时」 |
| 清空 Min / Max Cost Time | Min 补 `0`、Max 补 `999` |
| 折叠开关收起 | Host IP / User ID / Error Code / Rule Result 的值清空 |

### 2.8 校验时机

| 控件 | 时机 | 不合法时 |
|---|---|---|
| Server Number | 点 `Search` 时 | 拦住，不发请求 |
| EQP / Carrier / Lot（星号） | **即时** | 错误文案；点 `Search` 被拦住（同时间控件） |
| TID | — | `*` 当普通字符，不拦 |
| 开始时间 / 结束时间 | 即时 | 错误文案；点 `Search` 被拦住 |
| Min / Max Cost Time | 即时 | 错误文案；点 `Search` 被拦住 |

---

## 三、结果列表

### 3.1 逐批加载（游标式，无传统分页）

| 项 | 口径 |
|---|---|
| 形态 | 列表回显 Search 结果，**触底加载更多**（无页码、无分页组件） |
| 每批条数 | **500 条**，后端定，前端不传 |
| 首次入参 | 查询条件 + `cursor` = **空串** |
| **触底判定** | 列表滚动容器滑到**最底部**（最后一行进入视口）即视为触底，触发下一批加载；不到底不加载 |
| **触发控制** | 仅当**上一次 `cursor` 非空**且**当前无在途请求**时才触发；加载中再次触底**不重复发请求**（防抖） |
| 触底加载 | 滚动到列表最底部时，按**上一次 `cursor`** 决定是否再调：`cursor` 为空 ⇒ 不再调 |
| 再调入参 | 查询条件不变；`cursor` = **上一次返回的 `cursor` 原样回传**（前端不解析） |
| 追加方式 | 新结果**追加到列表底部**；追加后**保持当前滚动位置**，不自动跳顶、也不自动滚到新行起点 |
| 加载中 | 提示正在加载下一批 |
| **加载失败** | 请求失败时**不推进 `cursor`**（沿用上一次成功返回的 `cursor`），已加载行保留；底部显示「加载失败 · 点击重试」，点重试重新拉同一批 |
| 总条数 | **不显示** |
| 全部取完 | `cursor = 空串` 后，**最底部显示「搜索完毕」**、前端不再调 |

### 3.2 列

列顺序固定，分五段：

| 段 | 列 | 默认 | 可否隐藏 |
|---|---|---|---|
| 恒显示（14） | Environment、Host IP、Server ID、Rule Name、Request Type、Start Time、End Time、Rule Result、Error Code、EqpID、Lot ID、Carrier ID、User ID、TID | 显示 | 不可 |
| 可隐藏（3） | Total Cost Time、Item Cost Summary、UnAccounted Cost | 显示 | 可 |
| 可选（1） | EXEC_STATUS | **不显示** | 勾选才出 |
| 动态耗时（N） | 由 Lock Object / Call Sys 决定，N = 两个多选选中的项数之和 | — | — |
| 固定末列（1） | Server Hang | 显示 | 不可 |

**列与块文档字段对照**

| 列名 | 块文档字段 | 备注 |
|---|---|---|
| Environment | `ENV` | |
| Host IP | `HOSTIP` | |
| Server ID | `SERVER_ID` | |
| Rule Name | `RULENAME` | 对 Txn 行存的是 Txn Name |
| Request Type | `REQUEST_TYPE` | 只有 `Rule` / `TXN` 两个值，兼作 Rule / Txn 的区分列 |
| Start Time | `START_TIME` | |
| End Time | `END_TIME` | |
| Rule Result | `RULE_RESULT` | |
| Error Code | `ERR_CODE` | 多值 |
| EqpID | `EQPID` | 多值 |
| Lot ID | `LOTID` | 多值 |
| Carrier ID | `CARRIERID` | 多值 |
| User ID | `USERID` | 多值（展示首值 + 角标） |
| TID | `TID` | 多值 |
| Total Cost Time | `TOTAL_COST_MS` | 毫秒存、**秒**显 |
| Item Cost Summary | `COST_SUM_MS` | 毫秒存、**秒**显 |
| UnAccounted Cost | `UNACCOUNTED_COST_MS` | 毫秒存、**秒**显 |
| EXEC_STATUS | `EXEC_STATUS` | 进行中 / 已完成 / 中断 / 超时封口 |

**耗时三列显示单位 = 秒**（字段存毫秒，显示时 ÷ 1000）。

### 3.3 列设置抽屉

入口：列表下方的**「可选列」按钮**，点击打开抽屉。

抽屉内容共四样：

1. 可隐藏三列的显隐勾选（Total Cost Time、Item Cost Summary、UnAccounted Cost），默认勾上
2. EXEC_STATUS 的显隐勾选，默认不勾
3. `Lock Object` 多选下拉，进页面调 `GET /telemetry-hub/api/v1/sys_misc/lock_object/list` 取候选（Misc，本篇只消费）
4. `Call Sys` 多选下拉，进页面调 `GET /telemetry-hub/api/v1/sys_misc/call_sys/list` 取候选（Misc，本篇只消费）

| 项 | 口径 |
|---|---|
| 列拖拽排序 | **不做** |
| 恢复默认 | **不设**该按钮 |
| Lock Object / Call Sys 记忆 | **记住上次勾选**（存浏览器本地） |
| 点「确认」后 | **不重新查询** —— 按已加载的全部行**重新渲染主界面的列**：勾上的就地追加、取消勾选的就地撤掉，行数据不动，不重查接口 |
| 列值从哪来 | 一律取**已加载行的接口返回参数**（`rule_info/page` 出参 `contents[]`，见 §5.1）：可隐藏三列与 EXEC_STATUS 直接取出参里的同名字段；动态耗时列按 `item` + `group` 从出参 `costBreakDown[]` 里筛 |

#### 动态耗时列

| 项 | 口径 |
|---|---|
| 生成规则 | 每选中一个锁对象 → 追加一列；每选中一个调用系统 → 追加一列。选 N 项追加 N 列 |
| 列名 | 锁 → `Lock` **+ 一个空格 +** 对象名；调用 → `Call` **+ 一个空格 +** 系统名。例：`Lock EQP`、`Call AMA` |
| 位置 | 追加在列表最后，**`Server Hang` 列之前** |
| 取值 | 从**已加载行的接口返回参数**里筛：出参 `costBreakDown[]` 中 `item` + `group` 命中本列的那一条，取其 `summary` 回显到列表（该值在后端的来源是块文档 `COST_BREAKDOWN`，字段权威 `09` §四） |
| 单位 | 秒 |
| 缺该项耗时 | 该单元格**显示空** |

### 3.4 多值字段展示

`EQPID` / `LOTID` / `CARRIERID` / `TID` / `ERR_CODE` 一个块里可能有多个值，列里**显示首值 + 角标**（同 `04` §7.1）。

### 3.5 Server Hang 列

| 项 | 口径 |
|---|---|
| 位置 | 列表**最后一列，永远最后** |
| 形态 | 行内操作按钮，**按钮带数量**，如 `Hang (3)` |
| 数量 > 0 | 按钮可点击 → 打开 **Server Hang 弹框** |
| 数量 ≤ 0 | 按钮不可点击 |
| 数据来源 | 数量 = page 出参 `hangCount`（`HANG_LIST` 长度，§5.1）；弹框内容 = 10 号接口 `rule_info/hang_list`（§5.4） |
| 本期 | Hang **未落库**：列照出现，按钮恒不可用（按 `≤ 0` 判定）、点不开；落库后再启用 |

> **落库形态已定**：块文档嵌套数组 `HANG_LIST`，每条 **8 项** —— Start / End 两行的行 ID + 完整原文、Hang Reason、耗时、起止时间。判定与配置归模块 5 **Server Hang Reason Config**（`模块5-系统管理/01`），运行在派生服务。落库后启用：行内按钮按「数量 > 0 可点击 / ≤ 0 不可点击」判断，弹框内容见下（弹框加 Hang Reason 列**推后**，先做后端）。

#### Server Hang 弹框

| 项 | 口径 |
|---|---|
| 触发 | 点行内的 `Server Hang` 按钮 |
| 形态 | **弹框** |
| 内容 | 列表显示该块**全部 Server Hang List** |
| 列（按序） | 开始行、结束行、耗时、开始行日志、结束行日志 |
| 开始行 / 结束行 | 该行的**日志时间** |
| 耗时 | **秒，3 位小数** |
| 开始行日志 / 结束行日志 | 该行的**日志原文** |
| 按钮 | **只有「关闭」** |
| 排序 | 按**开始行时间正序** |
| 本期 | 按钮恒不可用、弹框开不了；落库后启用 |

### 3.6 列表交互与状态

**选中**

| 项 | 口径 |
|---|---|
| 模式 | **多选** —— 可同时勾选 1~N 行 |
| 怎么选中 | **行首复选框**与**点击整行**都生效 |
| 选中后 | `Rule Log` 在**恰好选中一行**时可用（弹窗按单块打开）；`Raw Log` 在**选中 ≥1 行**时可用 |
| 取消选中 | 再次点击 / 取消勾选即取消该行；全部取消后两个按钮不可用 |
| 保留范围 | **加载更多保留** —— 触底加载追加新行后仍保持已勾选项；**重新 `Search` / 点 `重置` 则一律清空** |

**列表区状态**

| 状态 | 口径 |
|---|---|
| 空结果（查到 0 条） | 下方 `Export` / `Rule Log` / `Raw Log` **三个按钮都不可用** |
| 加载中 | `Export` / `Rule Log` / `Raw Log` **三个按钮都不可用** |
| **进行中的块** | `EXEC_STATUS = 进行中` —— 表示该块仍在运行、行上的 `End Time` / 耗时 / `Hang (N)` 是**当前已推进的部分值**，需等待完成 |


---

## 四、下方操作按钮

列表**选中模式 = 多选**（可同时勾选 1~N 行）。按钮共四个：

> **入参里的「块 `blockId`」从哪来**：取**本页列表出参对象里的 `blockId` 字段**（`rule_info/page` 出参 `contents[].blockId`，值 = 块文档 `_id`）。该字段**不出列**，只作 `Rule Log` / `rule_info/detail` / `rule_info/hang_list` / 弹窗「全量下载」的入参（§5.3 / §5.4 / §5.5）；`detail` / `hang_list` / 全量下载另需同行的 `startTime`（定块索引），`detail` 再加 `cursor`（翻页）。`Raw Log` 另用**所有勾选行**的 `startLineId` + `startTime` 对象数组（§5.2）。

| 按钮 | 可用条件 | 动作 |
|---|---|---|
| Export | 列表**有值**时可用 | 把**当前已加载的全部行**导出到 Excel；**只导显示中的列**，隐藏列不导出 |
| Rule Log | **恰好选中一行**时可用（选中多行时不可用，避免弹窗歧义）；取消选中则不可用 | 用该行的块 `blockId` 调 `GET /telemetry-hub/api/v1/rule_info/detail` → 打开 **Rule Info Detail 弹窗** |
| Raw Log | **选中 ≥1 行**且**有 `DownloadRawLog` 权限**时可用；无权限按钮禁用 | 用**所有勾选行**的 `startLineId` + `startTime` 组成对象数组调 `POST /telemetry-hub/api/v1/rule_info/raw_log/download` → 下载原始日志，`.zip` |
| 可选列 | — | 打开列设置抽屉 |

### 4.1 Export

| 项 | 口径 |
|---|---|
| 可用条件 | 列表有值 |
| 范围 | **当前已加载的全部行** |
| 目标格式 | Excel |
| 列范围 | **只导显示中的列**，隐藏列不导出 |
| `Server Hang` 列 | **不导出**（它是按钮，不是数据） |
| 文件名 | `RuleInfo_<导出时刻 yyyyMMddHHmmss>.xlsx`（只带导出时刻） |

### 4.2 Rule Log → Rule Info Detail 弹窗

**弹窗结构**

```
┌─ Rule Info Detail ──────────────────────┐
│  全局搜索行                              │
│  ──────────────────────────────────      │
│  日志行（滚动区，按需加载）               │
│  ──────────────────────────────────      │
│  底部：全量下载 / 成因分析 / 退出         │
└──────────────────────────────────────────┘
```

**日志按需加载（游标式）**

| 项 | 口径 |
|---|---|
| 接口 | `GET /telemetry-hub/api/v1/rule_info/detail`（接口 9，§5.3） |
| 首次入参 | `blockId` = 选中行的块 `blockId`（列表出参的 `blockId` 字段）；`startTime` = 选中行的块首行时间（同出参）；`cursor` = **空串** |
| 返回 | `data.rawLogs` = `string[]`（重排、截断后的原始日志字符串，一行一条）；`data.cursor` = 下次翻页游标（**可为空，为空 = 翻页结束**） |
| 显示 | 按 `rawLogs` 顺序逐行显示原文 |
| 每批条数 | **后端定 500**，前端不传 |
| 触底加载 | 滚动到**最底部**时，按**上一次 `cursor`** 决定是否再调：`cursor` 为空 ⇒ 不再调 |
| 再调入参 | `blockId` / `startTime` = 同一个块不变；`cursor` = **上一次返回的 `cursor` 原样回传**（前端不解析） |
| 追加方式 | 新日志**追加到最底下** |
| 加载中 | 触底加载中 |
| 全部取完 | `cursor = 空串` 后，**最底部显示「搜索完毕」**、前端不再调 |

> 游标口径：`cursor` 是后端 `FvFetchCursorDocumentTxn` 的翻页游标，前端**只做原样回传、不解析**；后端在「行日志为空 / TXN 无 next cursor / 本包含 `END_LINE_ID`」三种情况下置空，表示翻页结束。`START_LINE_ID`（仅首包截起点）/ `END_LINE_ID`（每包截终点）作区间截断锚。

**日志行显示**：按日志**原文一行一条**，不做加工；长行**自动换行**（折行显示，不出横向滚动条）。

**全局搜索行**：只过滤**已加载到前端**的那部分日志行。

**重开弹窗**：关闭再打开**从头重新加载**（`cursor` 重新置空串）。

**底部按钮**

| 按钮 | 口径 |
|---|---|
| 全量下载 | **`cursor` 为空（翻页结束）、且有 `DownloadAllLog` 权限时按钮才出现**（无权限不出现）；入参 `blockId` + `startTime`（定块索引名），调 shared `FetchMESRuleFullLogs()` 取该块**全部日志行**，拼成 `.log` 打 `.zip` 下载（接口 11，§5.5） |
| 成因分析 | **暂存、禁用** —— 为后续的 AI 分析预留 |
| 退出 | 关闭弹窗 |

### 4.3 Raw Log

| 项 | 口径 |
|---|---|
| 可用条件 | **选中 ≥1 行**（可多选）；受「Raw Log 下载」`DownloadRawLog` 管控（§1.1） |
| 接口 | `POST /telemetry-hub/api/v1/rule_info/raw_log/download`（接口 8，§5.2） |
| 入参 | `DownloadMESRawLogRo`：`lines[{startLineId, startTime}]`（对象数组、成对传），取列表**所有勾选行**的同名出参（§5.1） |
| 后端做什么 | 把 `startTime` 还原为时间类型取年月定行索引、`startLineId` 取起始行拿首行 `LOG_FINGERPRINT` + `LOG_TIME`（块首行时间）；循环外按指纹集合调**公共聚合 TXN** 聚合出每个文件真实首行 / 末行 `LOG_TIME`（聚合索引 = 各 `LOG_TIME` 前后各加一月共三个月）；循环内按首行 `LOG_TIME` 定取数索引集合（**总是多加一个月**），以索引集合 + 指纹调公共方法 `FetchMESFileFullLog()` 取该物理文件全部原始行，读 `RawLogs` 按 Key 升序成流，以聚合最小 `LOG_TIME` 命名，打包成 `.zip` 下载 |
| 排序 | 公共方法内部按 `LOG_OFFSET` 升序编号，成流时读 `RawLogs` 按 Key 升序 |
| zip 内容 | 每个 `fingerprint` 一个 `.log`；按公共方法出参 `Environment` / `HostIPAddress` 建**两级文件夹分类**（`ENV/HostIP/`） |
| zip 内文件名 | `{FileName}_{首行 timestamp（yyyyMMddHHmmss）}.log`（`FileName` 取公共方法出参；timestamp 取第 4 步聚合出的该文件**最小 `LOG_TIME`** 转 14 位），如 `FABsrv.log_20260922154300.log` |

> **跟弹窗底部「全量下载」的区别**（刻意分成两个动作，不是同一个）：
>
> | | Raw Log | 弹窗 · 全量下载 |
> |---|---|---|
> | 作用域 | **物理文件级** —— 起始行涉及的每个 `fingerprint` 对应的全部行 | **块级** —— 本块自己的全部行 |
> | 取数 | 行索引按 `ids` 取起始行 → 逐个调公共方法 `FetchMESFileFullLog(fingerprint)` 取全文件 | 先把 `startTime` 还原为时间类型定块索引名，再调 shared `FetchMESRuleFullLogs(blockId)`（内部做块区间取全行 + 二级重排 + 首尾截断） |
> | 排序 | `FetchMESFileFullLog()` 内部按 `LOG_OFFSET` 升序编号，成流读 `RawLogs` 按 Key 升序 | 由 `FetchMESRuleFullLogs()` 内部重排为写入顺序（`RawLogs` 按 `OrderNumber` 升序） |
> | 产物 | `.zip`（每文件一个 `.log`，按方法出参 `Environment` / `HostIPAddress` 两级分文件夹） | `.zip`（内含一个 `.log`，文件名 `{RuleName}_{yyyyMMddHHmmss}.log`） |

## 五、接口

### 5.0 接口总表与全局约定

**服务归属**：本章 5 条接口全部在 **`telemetry-hub`** 服务下（与模块 2 的监控接口同服务）。下表路径是**服务内注册路径**（均以 `/api` 开头）；**前端调用时一律在前面加 `/telemetry-hub` 前缀**，如 `/telemetry-hub/api/v1/rule_info/page`，网关转发时去掉。

| # | 服务内路径 | 方法 | 用途 | 调用时机 |
|---|---|---|---|---|
| 7 | `/api/v1/rule_info/page` | `POST` | 结果查询（**块索引**，按 `cursor` 游标逐批取，后端 `FvFetchCursorDocumentTxn`、每批 500） | 点 `Search` / 触底加载 |
| 8 | `/api/v1/rule_info/raw_log/download` | `POST` | Raw Log 原始日志打包下载；有 `DownloadRawLog` 权限可调用 | 点 `Raw Log` |
| 9 | `/api/v1/rule_info/detail` | `GET` | 弹窗日志行，按 `cursor` 游标逐批取（后端 `FvFetchCursorDocumentTxn`，每批 500） | 点 `Rule Log` / 触底再调 |
| 10 | `/api/v1/rule_info/hang_list` | `GET` | Hang 明细（块内全部 Hang） | 点 `Hang (N)` |
| 11 | `/api/v1/rule_info/full_log/download` | `POST` | 弹窗全量下载（入参 `blockId` + `startTime` 定块索引，调 shared `FetchMESRuleFullLogs()`，块级全部行拼 `.log` 打 `.zip`）；有 `DownloadAllLog` 权限可调用 | 弹窗点「全量下载」 |

> **Misc 候选接口不在本章定义**：Environment / Host IP / Server Category / Rule Result / Lock Object / Call Sys 六个下拉候选归模块 5 `System Misc`（`FvMisc`，权威 `模块5-系统管理/02-System Misc.md` §4.4），本篇只在 §2.2 / §2.3 / §3.3 的控件处标注调用 URL、**只消费不复刻规格**；接口异常时下拉为空、不阻断页面其他部分。

**全局约定**（引用既有后端设计，本篇不另立）

| 项 | 约定 | 来源 |
|---|---|---|
| 时间格式与还原 | 各接口入参 `startTime` / `endTime` 与出参 Start Time / End Time 一律 `yyyyMMddHHmmss`（14 位）；入参只给到分钟（`yyyyMMddHHmm`、缺秒）时**秒位补 `00` 归一**后再用；凡用于比对、定索引名、查询打点前，先还原为时间类型，不直接拿字符串截位 / 比大小 | 本篇 |
| 响应外壳 | 7 / 9 / 10 / 11 四条 REST 统一走全局响应包 `code` / `success` / `errMsg` / `data` / `txId`，业务数据一律放 `data`；成功 `code = OK`、`success` 输出 `0` / `1`；业务类失败 HTTP 恒 200。**8 / 11 号下载成功为文件流、不走外壳**，仅错误时走外壳 | 模块6 |
| 分页 | 7 / 9 号均按 `cursor` 游标逐批取（非页码），走 `FvFetchCursorDocumentTxn`、每批 500；7 号排序键 `START_TIME` + `_id`（`descTime` 控方向），游标翻页无 10000 条上限 | `04` §4.3 |
| 对象命名 | 入参 `Ro`、出参 `Dto` | 模块6 |
| 定位键 | 块按 `blockId` 定位（值 = 块文档 `_id`），取自接口 7 出参 `MESRuleInfoDto.blockId`；**不出列**；Raw Log 改用 `lines[{startLineId, startTime}]`（多行对象数组）、detail / hang_list / full_log/download 另需 `startTime`（定块索引），均取接口 7 同出参 | §4 |

### 5.1 接口 7 · `rule_info/page`（结果查询，游标逐批）

**URL / 方法**：`POST /api/v1/rule_info/page`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Search`（`cursor` 空）/ 触底加载更多。

**入参**（`QueryMESRuleInfoRo`，条件字段直接平铺在顶层，无 `parameters` 嵌套）

| 字段 | 类型 | 必填 | 比对字段（块索引） | 说明 |
|---|---|---|---|---|
| `cursor` | string | 否 | — | **首次为空串**（点 `Search`）；其后把上一次返回的 `cursor` **原样回传**（前端不解析） |
| `environment` | string | 否 | `ENV`（term） | Environment |
| `serverCategory` | string | 否 | `SERVER_CATEGORY`（term） | Server Category |
| `serverId` | string[] | 否 | `SERVER_ID`（terms，命中任一） | Category + Number 拼成的 ID 集合 |
| `startTime` / `endTime` | string | 是 | `START_TIME`（range 闭区间） | `yyyyMMddHHmmss`（缺秒补 `00`） |
| `ruleName` | string | 否 | `RULENAME`（term） | 精确比对，不支持模糊 |
| `tid` | string | 否 | `TID`（terms，命中任一） | 单项输入 |
| `eqpId` | string | 否 | `EQPID`（term / prefix，命中任一） | 单项输入，`ABC` 精确 / `ABC*` 前缀 |
| `carrierId` | string | 否 | `CARRIERID`（term / prefix，命中任一） | 单项输入，`ABC` 精确 / `ABC*` 前缀 |
| `lotId` | string | 否 | `LOTID`（term / prefix，命中任一） | 单项输入，`ABC` 精确 / `ABC*` 前缀 |
| `ipaddress` | string | 否 | `HOSTIP`（term） | Host IP |
| `userId` | string | 否 | `USERID`（terms，命中任一） | 单项输入 |
| `errorCode` | string | 否 | `ERR_CODE`（terms，命中任一） | 单项输入，不模糊 |
| `ruleResult` | string | 否 | `RULE_RESULT`（term） | Rule Result |
| `minRuleCost` / `maxRuleCost` | number | 是 | `TOTAL_COST_MS`（range，入参秒 ×1000） | **秒**，默认 `0` / `999`，值域 `0 ~ 99999.99` |
| `descTime` | bool | 否 | `START_TIME`（排序方向） | 默认 `false`；`true` = 倒排 |

```json
{
  "cursor": "",
  "environment": "PIRUN",
  "serverCategory": "FAB",
  "serverId": ["FABsrv.2", "FABsrv.10"],
  "startTime": "20260922154300",
  "endTime": "20260922164300",
  "ruleName": "JOBPREPRULE",
  "tid": "EAPReqJobInEx",
  "eqpId": "EQP-01",
  "carrierId": "CAR-01",
  "lotId": "LOT-01",
  "ipaddress": "10.18.100.1",
  "userId": "operator",
  "errorCode": "ORA-00001",
  "ruleResult": "CANCELRULE",
  "minRuleCost": 0,
  "maxRuleCost": 999,
  "descTime": false
}
```

**出参**：全局响应包 `data` = `MESRuleInfoDto` 集合：`contents[]` + `cursor`（下次加载游标，**可为空，为空 = 加载完毕**）

`contents[]` 元素 `MESRuleInfoDto`：

| 出参字段 | 类型 | 列表列 | OS 索引字段（块索引） | 说明 |
|---|---|---|---|---|
| `blockId` | string | — | 块 `_id` | **不出列**；9 / 10 号接口的入参来源 |
| `startLineId` | string | — | `START_LINE_ID` | **不出列、不显示**；块首行身份串，8 号接口（Raw Log）入参来源 |
| `environment` | string | Environment | `ENV` | |
| `ipaddress` | string | Host IP | `HOSTIP` | |
| `serverId` | string | Server ID | `SERVER_ID` | |
| `ruleName` | string | Rule Name | `RULENAME` | 单值 |
| `requestType` | string | Request Type | `REQUEST_TYPE` | 单值 |
| `startTime` | string | Start Time | `START_TIME` | **块首行时间**，格式 `yyyyMMddHHmmss`（与入参时间窗 `startTime` 同名不同义） |
| `endTime` | string | End Time | `END_TIME` | 单值，格式 `yyyyMMddHHmmss` |
| `ruleResult` | string | Rule Result | `RULE_RESULT` | 单值 |
| `tid` | string | TID | `TID` | 单值 |
| `errorCode` | string[] | Error Code | `ERR_CODE` | 多值，展示首值 + 角标 |
| `eqpId` | string[] | EqpID | `EQPID` | 多值，展示首值 + 角标 |
| `lotId` | string[] | Lot ID | `LOTID` | 多值，展示首值 + 角标 |
| `carrierId` | string[] | Carrier ID | `CARRIERID` | 多值，展示首值 + 角标 |
| `userId` | string[] | User ID | `USERID` | 多值，展示首值 + 角标 |
| `totalCostTime` | number | Total Cost Time | `TOTAL_COST_MS` | 毫秒存、秒显（÷1000） |
| `costSummary` | number | Item Cost Summary | `COST_SUM_MS` | 毫秒存、秒显（÷1000） |
| `unaccountedCost` | number | UnAccounted Cost | `UNACCOUNTED_COST_MS` | 毫秒存、秒显（÷1000） |
| `execStatus` | string | EXEC_STATUS | `EXEC_STATUS` | 可选列 |
| `hangCount` | int | Server Hang 列（按钮数字） | `HANG_LIST` | **数组长度**；> 0 可点击、= 0 不可点击（§3.5）；明细走 10 号接口，**列表不带本体** |
| `costBreakDown[]` | object[] | 动态耗时列 | `COST_BREAKDOWN` | `{item, group, summary}`，取 `item` + `group` 命中那条 |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "contents": [
      {
        "blockId": "PROD_10.18.100.1_FABsrv.2_PROD_10.18.100.1_a1b2c3d4e5f60718_8012000_20260922154300123",
        "startLineId": "PROD_10.18.100.1_FABsrv.2_8012000_20260922154300123",
        "environment": "PIRUN",
        "ipaddress": "10.18.100.1",
        "serverId": "FABsrv.2",
        "ruleName": "JOBPREPRULE",
        "requestType": "Rule",
        "startTime": "20260922154300",
        "endTime": "20260922154302",
        "ruleResult": "PASS",
        "errorCode": [],
        "eqpId": ["EQP-01"],
        "lotId": ["LOT-01"],
        "carrierId": ["CAR-01"],
        "userId": ["operator"],
        "tid": "EAPReqJobInEx",
        "totalCostTime": 2333,
        "costSummary": 2100,
        "unaccountedCost": 233,
        "execStatus": "已完成",
        "hangCount": 0,
        "costBreakDown": [
          { "item": "LOCK", "group": "EQP", "summary": 1200 },
          { "item": "CALL", "group": "MCS", "summary": 900 }
        ]
      }
    ],
    "cursor": "eyJzb3J0IjpbMTc5MDA4NzM4MDEyMywiUFJPRF8xMC4xOC4xMDAuMV9GQUJzcnYuMl84MDEyMDAwXzIwMjYwOTIyMTU0MzAwMTEwMCJdfQ=="
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**

1. **前置校验**：先把入参 `startTime` / `endTime` 缺秒补 `00` 归一为 `yyyyMMddHHmmss`、**还原为时间类型**，再做 `startTime ≤ endTime` 比对、并作为后续查询时间窗的打点值；仅两条——`minRuleCost ≤ maxRuleCost`、`startTime ≤ endTime`；任一不满足 ⇒ `ParameterInvalid`，不查库。其余字段不做合法性校验。
2. **定块索引**：把第 1 步已还原的入参 `startTime` / `endTime` 取年月（`yyyy.MM`），生成块索引名 `mes-log-exec-{yyyy.MM}`；**两端跨月时按区间展开、中间差几个月就补几个月的块索引**（如 `2026.09` ~ `2026.11` 补齐 `mes-log-exec-2026.09` / `mes-log-exec-2026.10` / `mes-log-exec-2026.11`），一次查多个索引。
3. **调基础游标 TXN**：在上一步定好的块索引上，调 `FvFetchCursorDocumentTxn` 按 TXN 入参要求填值并调用。填值项：每批 **500** 条、排序键 `START_TIME` + `_id`（`descTime` 作方向开关，默认升序 / `true` 倒排）、查询条件（见「入参」表各过滤字段；时间窗打 `startTime` ~ `endTime`、成本窗打 `minRuleCost` ~ `maxRuleCost`）；**首次不传 `after_search`，其后传入参 `cursor`**。
4. **定输出 cursor**：本批为空 或 TXN 返回的 next cursor 为空 ⇒ 本次 `cursor` = 空串（加载完毕）；否则 `cursor` = TXN 返回的 next cursor。
5. **组装出参**：TXN 返回的每块逐字段映射——`_id` → `blockId`；`START_LINE_ID` → `startLineId`（不出列、不显示，供 8 号接口用）；`startTime` 取块索引 `START_TIME`（块首行时间，与入参时间窗 `startTime` 同名不同义）；`hangCount = HANG_LIST.length`（**只取长度，不带 HANG_LIST 本体**）；耗时三列原样回传毫秒、前端显示时 ÷1000；`costBreakDown` 从 `COST_BREAKDOWN` nested 取 `ITEM` + `GROUP` 命中的 `SUM_MS` → `summary`。

> `serverId` 由 Server Category + Server Number 拼成（`FABsrv.2` / `FABsrv.10` / `FABsrv.20`），命中任一即可；`startTime` / `endTime` 格式 `yyyyMMddHHmmss`（只给到分钟则秒位补 `00`）；`minRuleCost` / `maxRuleCost` **秒、原样传**（不 ×1000）；`descTime` 布尔，`true` = 倒排。
> 比对方式（`term` / `terms` / `prefix` / `range`）由 `FvFetchCursorDocumentTxn` 按字段类型落地，本篇只列「入参 ↔ 块索引字段」对应关系；`tid` / `eqpId` / `carrierId` / `lotId` / `userId` / `errorCode` 六项在块索引侧为多值字段，命中任一即算。
> **模糊匹配**（仅 `eqpId` / `carrierId` / `lotId` 三项支持，`ruleName` 等其余字段一律精确）：`ABC` = 精确（`term`）、`ABC*` = 前缀（`prefix`，值以 `ABC` 开头）；**仅尾部允许单个 `*`**，`*` / `*ABC` / `AB*C` / `ABC**` 判非法 → 输入时即时校验、点 `Search` 拦住不发请求，空 = 不过滤。三项在块索引侧均为多值字段，命中任一即算。
> **cursor 序列化约定**：后端对每一次的 cursor 都做 JSON 字符串化——出参时把 TXN 返回的 cursor（JSON 对象）序列化为字符串写入 `data.cursor`；前端原样回传后，后端反序列化回 `FvFetchCursorDocumentTxn` 使用的 JSON 对象作 `after_search`。前端全程只见字符串、不解析。

### 5.2 接口 8 · `rule_info/raw_log/download`（原始日志打包下载）

**URL / 方法**：`POST /api/v1/rule_info/raw_log/download`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Raw Log`。**权限**：有「Raw Log 下载」`DownloadRawLog` 权限可调用、无则禁止（前端按钮禁用，后端亦校验；§1.1）。

**入参**（`DownloadMESRawLogRo`）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `lines` | object[] | 是 | 勾选行集合（1~N 行），每行一个 `{startLineId, startTime}` 对象，取自接口 7 出参同名对象；字段成对传，避免错位。指纹总数上限见步骤 3 |

`lines[]` 元素：

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `startLineId` | string | 是 | 块首行身份串；取自接口 7 出参 `MESRuleInfoDto.startLineId`（块索引 `START_LINE_ID`，不出列） |
| `startTime` | string | 是 | 块首行时间；取自接口 7 出参 `MESRuleInfoDto.startTime`（块索引 `START_TIME`，`yyyyMMddHHmmss`） |

```json
{
  "lines": [
    {"startLineId": "PROD_10.18.100.1_FABsrv.2_8012000_20260922154300123", "startTime": "20260922154300"},
    {"startLineId": "PROD_10.18.100.2_FABsrv.10_8012000_20260922160000123", "startTime": "20260922160000"}
  ]
}
```

**出参**：**`.zip` 文件流**，不走响应外壳（错误时走外壳）。zip 内按公共方法出参 `Environment` / `HostIPAddress` 建**两级文件夹**（如 `PIRUN/10.18.100.1/`）；每个 `fingerprint`（物理文件）一个 `.log`，文件名 = `{FileName}_{首行 timestamp（yyyyMMddHHmmss）}.log`（`FileName` 取公共方法出参；timestamp 取第 4 步聚合出的该文件**最小 `LOG_TIME`**，转 14 位后如 `20260922154300`）。

**逻辑（By Step，后端）**

1. **校验入参**：`lines` 数组非空（至少 1 个元素）；每个元素的 `startLineId`、`startTime` 均非空，任一为空 ⇒ `ParameterInvalid`。
2. **定行索引**：把 `startTime`（`yyyyMMddHHmmss`）**还原为时间类型**后取年月（`yyyy.MM`），生成行索引名 `mes-log-line-{yyyy.MM}`（如 `20260922…` → `mes-log-line-2026.09`），供第 3 步按 `_id` 点查起始行取指纹用。
3. **取起始行**：把 `lines[]` 各元素的 `startLineId` 组成 `ids` 集合（页面勾选 N 行 → N 个元素），调基础 `FvFetchDocumentTxn` 按 `_id` 取回这些行文档；从每个起始行取 `LOG_FINGERPRINT`（定物理文件）与 `LOG_TIME`（块首行时间，定取数索引用），得到「指纹 + 首行时间」集合；**`ENV` / `HOSTIP` / `LOG_FILE` 不在此取，改由公共方法出参提供**（第 6 步）；任一 `id` 取不到 ⇒ 整单失败；**限制：最多允许下载 10 个指纹的文件，超过 ⇒ 接口直接报错**。集合内每一项走一遍步骤 5～8，全部完成后到步骤 9 统一打包。
4. **聚合取文件首尾时间**〔循环外〕：步骤 3 取到的是**块首行 `LOG_TIME`**（不是物理文件第一行时间），须先聚合出每个文件的真实首尾时间。以第 3 步得到的指纹集合为条件（`terms LOG_FINGERPRINT`），聚合索引取每个起始行 `LOG_TIME` 取年月后**前后各加一个月**（共三个月 `yyyy.MM`，如首行 `2026.09` → `2026.08` + `2026.09` + `2026.10`）组成索引名集合；在该索引集合上调**公共聚合 TXN** 按 `LOG_FINGERPRINT` 分组聚合（后端不自写），取每个指纹的最小 `LOG_TIME`（= 文件真实首行时间，供第 8 步命名）与最大 `LOG_TIME`。
5. **定取数索引集合**〔循环内〕：对第 3 步集合中的每一项，把该项 `LOG_TIME` **还原为时间类型**取年月（`yyyy.MM`），生成行索引名 `mes-log-line-{yyyy.MM}`；**总是多加一个月**，即再取次月索引 `mes-log-line-{yyyy.MM+1}`，两者组成该项的索引名集合（如首行 `2026.09` → `mes-log-line-2026.09` + `mes-log-line-2026.10`），覆盖物理文件跨月落行的情况，供第 6 步取全文件用。不再按 `LOG_FINGERPRINT` 聚合。
6. **调公共方法取全文件**〔循环内〕：以第 5 步当前项的索引名集合 + 第 3 步当前项 `LOG_FINGERPRINT` 为条件，调公共方法 `FetchMESFileFullLog()`（`10` §M07），取回该物理文件的**全部行**。方法内部完成「按索引集合 + 指纹捞全 → 按 `LOG_OFFSET` 排序 → `RawLogs` 按序编号」，出参 `MESFileRawLogEntity` = `FileName` / `Environment` / `HostIPAddress` / `ServerCategory` / `RawLogs`；本接口不重复这些动作，`ServerCategory` 不用。
7. **排序成流**〔循环内〕：取方法出参 `RawLogs`（`Map<number, string>`，K = 排序后从 1 起的编号、V = `LOG_RAW`），**按 Key 升序**遍历，把每个 Value 依次写成字节流（一行一条、行尾 `\n`、UTF-8 无 BOM、不加表头注释）；不再自行按 `LOG_OFFSET` 排序。
8. **命名与分类**〔循环内〕：当前项指纹一个 `.log`——两级文件夹取方法出参 `Environment` / `HostIPAddress`（如 `PIRUN/10.18.100.1/`）；文件名 = `{FileName}_{首行 timestamp（yyyyMMddHHmmss）}.log`，`FileName` 取方法出参，timestamp 取**第 4 步聚合出的该项最小 `LOG_TIME`** 转 14 位（如 `20260922154300`），不再取步骤 3 的块首行 `LOG_TIME`。
9. **打包输出**：全部 `.log` 连同文件夹层级打进一个 `.zip`，流式输出（响应头 `Content-Type: application/zip`、`Content-Disposition: attachment; filename=...`）。

> 与旧口径的差异：入参从 `blockIds[]`（块 `_id`）改为勾选行的 `lines[{startLineId, startTime}]` 对象数组（多行）；取数改为「行索引 `ids` 取起始行（最多 10 个指纹） → 循环外按指纹集合聚合取文件真实首尾时间（公共聚合 TXN，索引用各 `LOG_TIME` 前后各加一月共三个月） → 循环内按各项首行 `LOG_TIME` 定索引集合（多一月）→ 以索引集合 + 指纹调公共方法 `FetchMESFileFullLog()` 取全文件 → 读 `RawLogs` 按 Key 升序成流 → 以聚合最小 `LOG_TIME` 命名分类 → 循环外统一打包」；文件名 / 两级文件夹的来源从首行 `LOG_FILE` / `ENV` / `HOSTIP` 改为公共方法出参 `FileName` / `Environment` / `HostIPAddress`，文件名样式 `{FileName}_{首行 timestamp}` 不变（timestamp 来源改为聚合最小 `LOG_TIME`）。
> 与 §4.2 弹窗底部「全量下载」的区别（刻意两个动作）：本接口是**物理文件级**（起始行涉及的每个 `fingerprint` 对应的全部行、按文件分 `.log`、zip）；弹窗那个是**块级**（本块自己的全部行、一个 `.log`）。

### 5.3 接口 9 · `rule_info/detail`（弹窗日志逐批取）

**URL / 方法**：`GET /api/v1/rule_info/detail`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Rule Log` 首次调（`cursor` 空）；日志文本框触底、且上一次 `cursor` 非空时再调。

**入参**（`QueryMESRuleLineLogRo`，URL 参数）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `blockId` | string | 是 | 取自接口 7 出参 `MESRuleInfoDto.blockId` |
| `startTime` | string | 是 | 块首行时间；取自接口 7 出参 `MESRuleInfoDto.startTime`（块索引 `START_TIME`，`yyyyMMddHHmmss`），用于定块索引名 |
| `cursor` | string | 否 | **首次为空串**；其后把上一次返回的 `cursor` **原样回传**（前端不解析） |

```json
{
  "blockId": "PROD_10.18.100.1_FABsrv.2_PROD_10.18.100.1_a1b2c3d4e5f60718_8012000_20260922154300123",
  "startTime": "20260922154300",
  "cursor": ""
}
```

**出参**：全局响应包 `data` = `MESRuleLineLogDto`

| 字段 | 类型 | 说明 |
|---|---|---|
| `rawLogs` | string[] | 重排、截断后的**原始日志字符串**集合，一行一条（`LOG_RAW`） |
| `cursor` | string | 下次翻页游标，**可为空**；为空 ⇒ 翻页结束（行日志为空 / TXN 无 next cursor / 本包含 `END_LINE_ID`），前端不再调 |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "rawLogs": [
      "09/22/26 15:43:00.12 FABsrv.2: JOBPREPRULE start",
      "09/22/26 15:43:01.10 FABsrv.2: Lock waiting EQP EQP-01"
    ],
    "cursor": "eyJzb3J0IjpbMTc5MDA4NzM4MDEyMywiUFJPRF8xMC4xOC4xMDAuMV9GQUJzcnYuMl84MDEyMDAwXzIwMjYwOTIyMTU0MzAwMTEwMCJdfQ=="
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**

1. **校验入参**：`blockId`、`startTime` 非空；`cursor` 可空（空 = 首次）。
2. **定块索引 + 取块信息**：把 `startTime`（`yyyyMMddHHmmss`）**还原为时间类型**后取年月（`yyyy.MM`），生成块索引名 `mes-log-exec-{yyyy.MM}`，在该索引里按 `blockId`（= 块 `_id`）`ids` 查块文档，取 8 字段——`START_TIME` / `END_TIME` / `START_LINE_ID` / `END_LINE_ID` / `ENV` / `HOSTIP` / `system.name` / `SERVER_ID`；取不到 ⇒ 报块不存在。
3. **定行索引**：把块 `START_TIME` ~ `END_TIME` 两端**还原为时间类型**后确定行索引名 `mes-log-line-{yyyy.MM}`（跨月按区间展开多个月），两端为**严格闭区间**。
4. **拼查询**：四 `term`（`system.name` + `ENV` + `HOSTIP` + `SERVER_ID`，即锁流三元组 + 固定系统名）+ `range LOG_TIME` 打 `[START_TIME, END_TIME]` 闭区间。
5. **调基础游标 TXN**：调 `FvFetchCursorDocumentTxn`，每批 **500** 条、按 `LOG_TIME` 与 `_id` 排序；**首次不传 `after_search`，其后传入参 `cursor`**。
6. **定输出 cursor**：三条件任一命中 ⇒ 本次 `cursor` = 空串——① 行日志为空；② TXN 返回的 next cursor 为空；③ **本包含 `END_LINE_ID`**。否则 `cursor` = TXN 返回的 next cursor。
7. **重排**：行日志非空时调重排方法（执行级还原二级重排：按 `LOG_FINGERPRINT` 分堆、堆间按文件时序、堆内按 `LOG_OFFSET` 升序，`04` §4.3）。
8. **首包截起点**：仅首次——在重排结果里找 `START_LINE_ID`，保留**含它及之后**的行、剔除之前的；**找不到 ⇒ `rawLogs` 输出空数组、但不影响 `cursor` 的输出**。
9. **截终点**：**无论首次与否**——检查重排（首包为第 8 步剩余）结果是否含 `END_LINE_ID`：含 ⇒ 只保留**含它及之前**的行、剔除之后的；不含 ⇒ 不按 `END_LINE_ID` 过滤。首包先做第 8 步、再做本步；后续翻页只做本步。
10. **出参**：把过滤后的行映射成 `rawLogs`（`LOG_RAW` 原文，一行一条）输出，连同第 6 步定的 `cursor`。

> **cursor 序列化约定**：后端对**每一次**的 cursor 都要做 JSON 字符串化——出参时把 TXN 返回的 cursor（JSON 对象）**序列化为字符串**写入 `data.cursor`（因此出参 `cursor` 为字符串类型，示例见上）；前端原样回传该字符串后，后端先**反序列化回 `FvFetchCursorDocumentTxn` 使用的 JSON 对象**，再作为 `after_search` 传入下一次调用。前端全程只见字符串、不解析。

> 与上一版口径的差异：入参从 `lastFingerprint` + `logOffset` 双游标改为单一 `cursor`（后端 TXN 的翻页游标，前端只原样回传）、新增 `startTime` 定块索引；出参从分页集合 + `MESRuleLineLogDto[]` 改为 `rawLogs`（字符串集合）+ `cursor`；翻页结束判据从 `finished` 改为 `cursor` 为空（含 `END_LINE_ID` 命中即结束）。

### 5.4 接口 10 · `rule_info/hang_list`（Hang 明细）

**URL / 方法**：`GET /api/v1/rule_info/hang_list`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点行内 `Hang (N)` 按钮；**本期 Hang 未落库、按钮恒不可用，接口预留不调用**。

**入参**（`QueryMESRuleHangRo`）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `blockId` | string | 是 | 取自接口 7 出参 `MESRuleInfoDto.blockId` |
| `startTime` | string | 是 | 块首行时间；取自接口 7 出参 `MESRuleInfoDto.startTime`（块索引 `START_TIME`，`yyyyMMddHHmmss`），用于定块索引名 |

```json
{
  "blockId": "PROD_10.18.100.1_FABsrv.2_PROD_10.18.100.1_a1b2c3d4e5f60718_8012000_20260922154300123",
  "startTime": "20260922154300"
}
```

**出参**：全局响应包 `data` = `MESRuleHangInfoDto` 对象集合，**不分页**（一个块内条数有限；按 `startTime` 升序，块内 `HANG_LIST` 本就按 `START_TIME` 升序存储、原样输出）

`data[]` 元素 `MESRuleHangInfoDto`（对应 §3.5 弹框列）：

| 字段 | 类型 | 说明 |
|---|---|---|
| `startTime` / `endTime` | string | 开始行 / 结束行的日志时间，格式 `yyyyMMddHHmmss` |
| `hangCostMs` | long | 耗时（毫秒），展示秒 3 位小数 |
| `startLineLog` / `endLineLog` | string | 开始行 / 结束行原文 |
| `hangReason` | string | Hang Reason（弹框加列推后，字段先带） |
| `startLineId` / `endLineId` | string | 行身份串，跳原文锚备用，不出列 |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": [
    {
      "startTime": "20260922154301",
      "endTime": "20260922154302",
      "hangCostMs": 1200,
      "startLineLog": "09/22/26 15:43:01.10 FABsrv.2: Lock waiting EQP EQP-01",
      "endLineLog": "09/22/26 15:43:02.30 FABsrv.2: Lock acquired EQP EQP-01",
      "hangReason": "EQP_BUSY",
      "startLineId": "PROD_10.18.100.1_FABsrv.2_8012000_20260922154301100",
      "endLineId": "PROD_10.18.100.1_FABsrv.2_8012000_20260922154302300"
    }
  ],
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**

1. **校验入参**：`blockId`、`startTime` 均非空；任一为空 ⇒ `ParameterInvalid`。
2. **定块索引**：把 `startTime`（`yyyyMMddHHmmss`）**还原为时间类型**后取年月（`yyyy.MM`），生成块索引名 `mes-log-exec-{yyyy.MM}`（如 `20260922…` → `mes-log-exec-2026.09`），作为本次取数的具体索引。
3. **取块文档的 `HANG_LIST`**：在第 2 步的索引里按 `blockId`（= 块 `_id`）`ids` 查询，`_source` 只要 `HANG_LIST`（nested）；取不到 ⇒ 报块不存在。
4. **映射出参**：`HANG_LIST` 本就按 `START_TIME` 升序存储，原样遍历，每条映射为 `MESRuleHangInfoDto`（`startTime` / `endTime` / `hangCostMs` / `startLineLog` / `endLineLog` / `hangReason` / `startLineId` / `endLineId`）——**不另排序、不分页**。
5. **出参**：`data` = 上述 Dto 集合；空 `HANG_LIST` ⇒ 空数组 `[]`。

> 与 §3.5 弹框的对接：弹框 5 列直接取 Dto 的「开始行 / 结束行 / 耗时 / 开始行日志 / 结束行日志」；`hangReason` 暂不出列（推后），`startLineId` / `endLineId` 不出列（跳原文锚备用）。**本期接口预留、前端不调用**。


### 5.5 接口 11 · `rule_info/full_log/download`（弹窗全量下载）

**URL / 方法**：`POST /api/v1/rule_info/full_log/download`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：弹窗底部点「全量下载」（`cursor` 空、有 `DownloadAllLog` 权限时按钮才出现；§4.2）。**权限**：有「弹窗全量下载」`DownloadAllLog` 权限可调用、无则禁止（前端按钮不出现，后端亦校验；§1.1）。

**入参**（`DownloadMESFullLogRo`）

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `blockId` | string | 是 | 取自接口 7 出参 `MESRuleInfoDto.blockId`（块 `_id`）；即 shared `FetchMESRuleFullLogs()` 的入参 |
| `startTime` | string | 是 | 块首行时间；取自接口 7 出参 `MESRuleInfoDto.startTime`（块索引 `START_TIME`，`yyyyMMddHHmmss`），**调用方法前用于定块索引名** |

```json
{
  "blockId": "PROD_10.18.100.1_FABsrv.2_PROD_10.18.100.1_a1b2c3d4e5f60718_8012000_20260922154300123",
  "startTime": "20260922154300"
}
```

**出参**：**`.zip` 文件流**，不走响应外壳（错误时走外壳）——zip 内一个 `.log`：该块全部日志行（shared `FetchMESRuleFullLogs()` 出参 `RawLogs`，按 `OrderNumber` 升序）拼成，一行一条、行尾 `\n`、UTF-8 无 BOM、不加表头注释。zip 内文件名 = `{RuleName}_{StartTime 转 yyyyMMddHHmmss}.log`（`RuleName` / `StartTime` 取公共方法出参，如 `JOBPREPRULE_20260922154300.log`）；zip 本身文件名 `MESRuleFullLog_<导出时刻 yyyyMMddHHmmss>.zip`。

**逻辑（By Step，后端）**

1. **校验入参**：`blockId`、`startTime` 均非空；任一为空 ⇒ `ParameterInvalid`。
2. **定块索引名**：把 `startTime`（`yyyyMMddHHmmss`）**还原为时间类型**后取年月（`yyyy.MM`），生成块索引名 `mes-log-exec-{yyyy.MM}`（如 `20260922…` → `mes-log-exec-2026.09`），作为本次取数的具体块索引。
3. **调 shared 公共方法**：调 `FetchMESRuleFullLogs()`（M04，`10-公共方法抽取方案.md` §M04），入参 `blockId`（块文档 `_id`，在上一步定好的块索引里定位）。取回 `MESRuleRawLogEntity`——`RuleName` / `Tid` / `StartTime` / `RawLogs`（`Map<OrderNumber, LOG_RAW>`，按 `OrderNumber` 升序即写入顺序）。定行索引、按区间取全行、二级重排、`START_LINE_ID` / `END_LINE_ID` 首尾截断**均在方法内部完成**，本接口不重复。
4. **生成文件流**：遍历 `RawLogs`，按 Key（`OrderNumber`）升序逐行写 `LOG_RAW`（一行一条、行尾 `\n`、UTF-8 无 BOM、不加表头注释），形成一个 `.log` 文件流。
5. **命名 + 打包**：`.log` 文件名 = `{RuleName}_{StartTime 转 yyyyMMddHHmmss}.log`——`RuleName` / `StartTime` 取第 3 步出参，`StartTime`（datetime）转 14 位 `yyyyMMddHHmmss`（如 `2026/09/22 15:43:00.123` → `20260922154300`）；把该 `.log` 打进一个 `.zip`，流式输出（响应头 `Content-Type: application/zip`、`Content-Disposition: attachment; filename=...`）。

> 与接口 8（`raw_log/download`）的区别（刻意两个动作）：本接口是**块级**（本块自己的全部行、一个 `.log` 打 `.zip`）；接口 8 是**物理文件级**（起始行涉及的每个 `fingerprint` 对应的全部行、按文件分 `.log`、zip、两级目录）。
> 与接口 9（`detail`）的关系：接口 9 走 `FvFetchCursorDocumentTxn` 按 `cursor` 逐批返回 `string[]` 供弹窗显示；本接口是弹窗全量下载，调 shared `FetchMESRuleFullLogs()` 一次取全、拼 `.log` 打 `.zip`。两者取数路径不同（游标逐批 vs 公共方法一次取全），不共用。
