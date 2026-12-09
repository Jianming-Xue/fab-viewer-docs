# 功能 2 · MES Rule 实效分析

| 项 | 内容 |
|---|---|
| 模块 | 模块 1 · 日志检索与分析 · 功能 2 |
| 使用者 | IT 运维 |
| 状态 | **已冻结** |

**入口**：**`rule-searching` 模块 → 一级菜单 `Searching` → 本页 `MES Rule 实效分析`**（与功能 1 `MES Rule Info` / 功能 3 `原始日志下载` 同属这一级菜单，为其下三个菜单之一）；权限＝**功能级（到本菜单）+ 一个下载动作**（`DownloadAllLog`），见 §1.1。

> 字段与取值一律以 `04-后台链路与数据模型.md` 为准；本文只记「哪个条件触发」。
>
> 本功能**不消费 Hang 数据** —— 两个列表都**无 `Server Hang` 列**；Server Hang 的展示出口只在功能 1。口径源头见模块 5 `01-Server Hang Reason Config.md`。

---

## 一、功能定位

| 项 | 内容 |
|---|---|
| 干什么 | 把**两条 Rule Info 日志**摆在一起比 —— 一条效率高的、一条效率低的，找出差异 |
| 页面布局 | 自上而下三段：**上＝Source 区**、**中＝Target 区**、**下＝对比区** |
| 角色 | **Source = 不好的那条**（被分析的问题样本）；**Target = 好的那条**（对照基准）。两个区进页面即分好角色，界面上带角色标记 |
| 两条怎么来 | **都在本页面各自检索** —— 两个区各有一套条件与 `Search` |

### 1.1 菜单位置与权限

| 项 | 内容 |
|---|---|
| 挂载位置 | **`rule-searching`** 模块下 |
| 一级菜单 | **`Searching`**（功能 1 / 2 / 3 都是这一级菜单下的菜单） |
| 本页 | **`MES Rule 实效分析`**（与功能 1 / 3 并列，为其下三个菜单之一；菜单名待确认） |
| 权限方式 | **功能级（到本菜单）+ 下载动作权限点**（`DownloadAllLog`），见下表 |

**权限点**

| # | 权限点 | 标识 | 限制行为 |
|---|---|---|---|
| 1 | **功能级（菜单）** | — | 一级菜单 `Searching` / 本页 `MES Rule 实效分析` 入口；有菜单权限才可进入、使用本页 |
| 2 | **「弹窗全量下载」** | `DownloadAllLog` | 控制对比区 `Download Rule Info` 按钮；有权限可下载 `.zip`、无权限禁止（按钮禁用） |

读类（两个区的检索 / 列表 / 选中 / Compare）不单独设权限，进入本菜单即可使用。

---

## 二、Source 区（不好的那条）

### 2.1 构成与排布

- 共 **5 个条件**，平铺排布
- 下方一个 `Search`，检索结果进 **Source Rule Info 列表**

### 2.2 检索条件（5 项）

| # | 控件 | 必填 | 取值来源 | 过滤块文档字段 | 匹配方式 | 不填 / 不选 |
|---|---|---|---|---|---|---|
| 1 | Environment | **是** | 进页面调 `GET /telemetry-hub/api/v1/sys_misc/env/list`（Misc，本篇只消费） | `ENV` | 等值 | 进页面**默认不选中**；为空则不能 `Search` |
| 2 | 开始时间 | **是** | 时间选择器，精确到分钟 | `START_TIME` | 区间下界 | — |
| 3 | 结束时间 | **是** | 时间选择器，精确到分钟 | `START_TIME` | 区间上界 | — |
| 4 | Rule Name | 否 | 手输 | `RULENAME` | **精确匹配**，不支持模糊 | 不过滤 |
| 5 | TID | **是** | 手输，单项值 | `TID`（keyword，可多值） | **精确匹配**，命中任一即算 | — |

**「不支持模糊」的含义**：Rule Name 按**原样精确匹配** —— 不做前缀匹配。填 `ABC` 只找值恰好是 `ABC` 的块。

**本区不含的条件**：Host IP、Server Category / Number、EQP、Carrier、Lot、Min / Max Cost Time、折叠区 4 项、`Desc Time` 开关 —— 本功能一概不设。

### 2.3 时间细则

- 过滤：`开始时间 ≤ START_TIME ≤ 结束时间`（闭区间）
- 初始值：结束时间 = 当前时刻；开始时间 = 当前时刻 − 1 小时
- 校验：任一值变化后**即时**校验
  - 规则 1：`开始时间 ≤ 结束时间`（**同分钟合法**）
  - 规则 2：两者差值 **≤ 1 天**
- 清空开始时间 → 自动补为「结束时间 − 1 小时」
- 清空结束时间 → 自动补为「开始时间 + 1 小时」
- 传参时间格式 `yyyyMMddHHmmss`（14 位）：界面只给到分钟，**秒位补 `00` 由前端传参前完成**

### 2.4 Search

| 项 | 口径 |
|---|---|
| 前置校验 | 点 `Search` 时先校验：**Environment 为空 / TID 为空 / 时间不合法 → 拦住，不发请求** |
| 结果去向 | 写入 **Source Rule Info 列表**（§2.5） |

**接口用法**：`POST /telemetry-hub/api/v1/rule_info/page`（接口 17）

| 项 | 用法 |
|---|---|
| 入参怎么填 | `environment` / `startTime` / `endTime` / `ruleName` / `tid` 五字段取自 §2.2 对应控件的值；`descTime = false`（按 `Start Time` 正序）；`cursor` 首次空串、其后原样回传上次出参的 `cursor` |
| 字段来源 | 条件字段直接平铺在请求体顶层（无 `parameters` 嵌套）；`tid` 为单项输入、精确匹配 |
| 出参怎么用 | `data.contents[]` 写入 Source 列表（§2.5）；`data.cursor` 为空串 = 取完，前端不再调 |

**出参字段**（`data.contents[]` 元素，照接口 17 出参；本功能无 `Server Hang` 列，故不列 `hangCount`）

| 出参字段 | 类型 | 列表列 | OS 索引字段（块索引） | 说明 |
|---|---|---|---|---|
| `blockId` | string | — | 块 `_id` | **不出列**；接口 18 / 11 的入参来源（§4） |
| `startLineId` | string | — | `START_LINE_ID` | **不出列、不显示**；本功能不使用 |
| `environment` | string | Environment | `ENV` | |
| `ipaddress` | string | Host IP | `HOSTIP` | |
| `serverId` | string | Server ID | `SERVER_ID` | |
| `ruleName` | string | Rule Name | `RULENAME` | 单值 |
| `requestType` | string | Request Type | `REQUEST_TYPE` | 单值；`Rule` / `TXN` |
| `startTime` | string | Start Time | `START_TIME` | **块首行时间**，`yyyyMMddHHmmss` |
| `endTime` | string | End Time | `END_TIME` | 单值，`yyyyMMddHHmmss` |
| `ruleResult` | string | Rule Result | `RULE_RESULT` | 单值；`CANCELRULE` 标红 |
| `tid` | string | TID | `TID` | 单值 |
| `errorCode` | string[] | Error Code | `ERR_CODE` | 多值，首值 + 角标 |
| `eqpId` | string[] | EqpID | `EQPID` | 多值，首值 + 角标 |
| `lotId` | string[] | Lot ID | `LOTID` | 多值，首值 + 角标 |
| `carrierId` | string[] | Carrier ID | `CARRIERID` | 多值，首值 + 角标 |
| `userId` | string[] | User ID | `USERID` | 多值，首值 + 角标 |
| `totalCostTime` | number | Total Cost Time | `TOTAL_COST_MS` | 毫秒存、秒显（÷1000） |
| `costSummary` | number | Item Cost Summary | `COST_SUM_MS` | 毫秒存、秒显（÷1000） |
| `unaccountedCost` | number | UnAccounted Cost | `UNACCOUNTED_COST_MS` | 毫秒存、秒显（÷1000） |
| `execStatus` | string | EXEC_STATUS | `EXEC_STATUS` | 可选列 |
| `costBreakDown[]` | object[] | 动态耗时列 | `COST_BREAKDOWN` | `{item, group, summary}`，按 `item` + `group` 命中那条 |

### 2.5 Source Rule Info 列表

| 项 | 口径 |
|---|---|
| 形态 | 列表，回显本区 `Search` 的结果，**触底加载更多**（游标式，无传统分页，见下「逐批加载」） |
| 条数 | **不假设 `TID` 只出一条** —— 命中几条就出几条 |
| 列 | 四段：恒显 14 列 → 可隐藏 3 列 → `EXEC_STATUS`（可选）→ 动态耗时列；**本功能无 `Server Hang` 列** |
| 列值来源 | 各列一律取接口 17 出参 `contents[]` 的同名字段；动态耗时列按 `item` + `group` 从出参 `costBreakDown[]` 筛 `summary` |
| 行内呈现 | `Rule Result = CANCELRULE` 单元格底色改红（只标该单元格、不加行首标记）；多值字段（Error Code / EqpID / Lot ID / Carrier ID / User ID / TID）显示**首值 + 角标**；耗时三列字段存毫秒、**显示秒**（÷ 1000） |
| 排序 | 按 **`Start Time` 正序**（旧 → 新）—— 与 Target 列表相反；接口入参 `descTime = false` |
| 选中 | **单选 1 条** —— 选中的这条即 `Source` |
| 列设置 | **不在本列表单独设** —— 与 Target 列表共用一份，见 §2.6 |

**列表列明细**（列顺序固定）

| 段 | 列 | 默认 | 可否隐藏 |
|---|---|---|---|
| 恒显示（14） | Environment、Host IP、Server ID、Rule Name、Request Type、Start Time、End Time、Rule Result、Error Code、EqpID、Lot ID、Carrier ID、User ID、TID | 显示 | 不可 |
| 可隐藏（3） | Total Cost Time、Item Cost Summary、UnAccounted Cost | 显示 | 可 |
| 可选（1） | EXEC_STATUS | 不显示 | 勾选才出 |
| 动态耗时（N） | 由 Lock Object / Call Sys 决定，N = 两个多选选中的项数之和 | — | — |

**列与块文档字段对照**（本功能无 `Server Hang` 列，下表去掉该项）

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
| User ID | `USERID` | 多值（首值 + 角标） |
| TID | `TID` | 多值 |
| Total Cost Time | `TOTAL_COST_MS` | 毫秒存、**秒**显 |
| Item Cost Summary | `COST_SUM_MS` | 毫秒存、**秒**显 |
| UnAccounted Cost | `UNACCOUNTED_COST_MS` | 毫秒存、**秒**显 |
| EXEC_STATUS | `EXEC_STATUS` | 进行中 / 已完成 / 中断 / 超时封口 |

**列设置抽屉**（两个列表共用一份，入口设在列表下方「可选列」按钮）：可隐藏三列与 `EXEC_STATUS` 的显隐勾选；`Lock Object` 多选下拉进页面调 `GET /telemetry-hub/api/v1/sys_misc/lock_object/list`、`Call Sys` 多选下拉调 `GET /telemetry-hub/api/v1/sys_misc/call_sys/list`（均 Misc，本篇只消费）；点确认后按已加载行就地重渲染列、不重查接口。动态耗时列每选一项追加一列，列名 `Lock <对象名>` / `Call <系统名>`，单位秒，缺该项显示空。

**逐批加载（游标式，无传统分页）**

| 项 | 口径 |
|---|---|
| 每批条数 | **500 条**，后端定，前端不传 |
| 首次入参 | 查询条件 + `cursor` = 空串 |
| 触底判定 | 列表滚到最底部（最后一行进入视口）即触发下一批；不到底不加载 |
| 触发控制 | 仅当上一次 `cursor` 非空、且当前无在途请求时才触发；加载中再次触底不重复发请求 |
| 再调入参 | 查询条件不变；`cursor` = 上一次返回的原样回传（前端不解析） |
| 追加方式 | 新结果追加到底部，保持当前滚动位置，不跳顶 |
| 全部取完 | `cursor = 空串` 后显示「搜索完毕」，前端不再调 |
| 不显示 | 无页码、无分页组件、无总条数 |

### 2.6 与 Target 列表的列联动

| 项 | 口径 |
|---|---|
| 联动对象 | Source 列表 ⇄ Target 列表 |
| 联动范围 | **非恒显列**：可隐藏三列（Total Cost Time / Item Cost Summary / UnAccounted Cost）、`EXEC_STATUS`、动态耗时列 |
| 列设置入口 | **只做一份** —— 勾选 / 取消一次，两个列表**同时变**；列的**顺序也共用** |
| 横向滚动 | 两个列表**同时左右滚动**（横向滚动位置同步） |
| 恒显 14 列 | 两边固定一致，不参与联动 |

> 因为列集合与顺序共用，两个列表的列位天然对齐 —— 这是「同时左右滚动」能成立的前提。

### 2.7 列表下方按钮

| 项 | 口径 |
|---|---|
| 按钮 | **只有 `Export` 一个** —— 不设 `Rule Log` / `Full Log`（本功能的日志查看在对比区，不落在列表上） |
| 可用条件 | 列表有值 |
| 范围 | 已加载的全部行；只导显示中的列，隐藏列不导出（本功能无 `Server Hang` 列） |
| 目标格式 | Excel |
| 文件名 | `Source_RuleInfo_<yyyyMMddHHmmss>.xlsx` —— 带 **`Source_` 前缀**，与 Target 的导出区分 |
| 列设置入口 | 与 Target 列表**共用一份**（§2.6），不单独设 |

---

## 三、Target 区（好的那条）

### 3.1 启用门禁

| 项 | 口径 |
|---|---|
| 先决条件 | **Source 列表选中 1 条之后**，Target 区才可用 |
| Source 未选中 | Target 区**所有条件与按钮一律禁用**（置灰，不可填、不可点） |
| 与 Source 的关系 | Target 的筛选**建立在已选中的 Source 行之上** —— 先定 Source，再按 Source 去筛 Target |

### 3.2 开关（Same X）

Target 区最上面是一组「Same X」开关，共 **7 个**，逐一对应 Source 行的同名字段：

| # | 开关 | 含义 | 对应块文档字段 / 入参字段 |
|---|---|---|---|
| 1 | Same Environment | 与选中的 Source 保持相同的环境名 | `ENV` → `environment` |
| 2 | Same Host IP | 与选中的 Source 保持相同的 IP 地址 | `HOSTIP` → `ipaddress` |
| 3 | Same ServerID | 与选中的 Source 保持相同的 Server ID | `SERVER_ID` → `serverId` |
| 4 | Same EQP | 与选中的 Source 保持相同的 EQP ID | `EQPID` → `eqpId` |
| 5 | Same Carrier | 与选中的 Source 保持相同的 Carrier | `CARRIERID` → `carrierId` |
| 6 | Same Lot | 与选中的 Source 保持相同的 Lot ID | `LOTID` → `lotId` |
| 7 | Same Rule Result | 与选中的 Source 保持相同的 Rule Result | `RULE_RESULT` → `ruleResult` |

**7 个开关进页面时默认全部关闭**；关闭即该字段不参与过滤（见 §3.3）。

### 3.3 条件与时间

**Environment**

| 项 | 口径 |
|---|---|
| `Same Environment` 未勾选 | Target 自己的 Environment 下拉**可用** —— 进页面调 `GET /telemetry-hub/api/v1/sys_misc/env/list`（Misc，本篇只消费） |
| `Same Environment` 勾选 | 值直接取**选中那条 Source 行的 `ENV`** |
| 必填 | **是** |

**时间**

| 项 | 口径 |
|---|---|
| 控件 | Target 区**有自己的 Start Time / End Time 两个时间选择器** —— 与 Source 区的时间各自独立、互不影响 |
| 必填 | **是**（默认不能为空） |
| 默认值 | 与 Source 区一致：结束 = 当前时刻、开始 = 当前时刻 − 1 小时 |
| 细则 | 同 §2.3（闭区间、同分钟合法、差 ≤ 1 天、清空一端补另一端、传参 14 位缺秒补 00） |

**其余 6 个开关（Host IP / ServerID / EQP / Carrier / Lot / Rule Result）**

| 项 | 口径 |
|---|---|
| 未勾选 | 该字段**不参与 Target 的过滤** |
| 勾选 | 取**选中那条 Source 行的同名字段值**作为 Target 的过滤条件 |

### 3.4 恒随 Source 的项 / 不参与的项

| 项 | 口径 |
|---|---|
| Rule Name | Target 区**不设该条件** —— 过滤时**恒带**选中 Source 行的 `RULENAME`（无开关，不可改） |
| TID | Target 区**不设该条件**，**不参与** Target 的过滤（可以与 Source 不同） |

### 3.5 Source 变化时的清理

| 触发 | 处理 |
|---|---|
| Source 换选另一行 | **清空 Target 区** —— 条件复位到初始态、结果列表清空、7 个开关回到全关 |
| Source 取消选中 | 同上 |

### 3.6 搜索区

| 项 | 口径 |
|---|---|
| 形态 | 一个 `Search` 按钮，由 `Deep Search` 开关切换检索模式 |
| `Deep Search` 进页面默认状态 | **打开** —— 默认走深度检索 |
| `Deep Search` 关闭 | 执行**快速检索** —— 结果**只输出第一行** |
| `Deep Search` 打开 | 执行**深度检索** —— 结果**按游标逐批输出多行** |
| 两者的必然差异 | **结果条数** —— 快速只输出第一行，深度逐批输出多行 |
| 两者的共同点 | **检索条件与排序方法完全相同**，只是输出条数不同；时间区间一律用 **Target 自己的 Start Time / End Time**（§3.3），与 Source 的时间无关 |

> 界面**不设**「搜索耗时上限」输入项（检索超时保护归后端请求超时，不进界面）。

**快速检索口径**

| 项 | 口径 |
|---|---|
| 用的条件 | 恒带的 `RULENAME` + 勾上的 `Same X` 字段 + 本区指定的 `Environment` |
| 时间范围 | **Target 自己的 Start Time ~ End Time** |
| 排序 | 按 `Start Time` **倒排**（接口入参 `descTime = true`） |
| 排除 | **排除 Source 那一行** |
| 结果 | 取排序后的**第一行** |
| 列表 | Target 列表**默认选中这一行** |

**深度检索口径**

| 项 | 口径 |
|---|---|
| 用的条件 | 同快速检索 |
| 时间范围 | **Target 自己的 Start Time ~ End Time** |
| 排序 | 同快速检索（按 `Start Time` 倒排） |
| 排除 | **排除 Source 那一行** |
| 结果 | **多行**，走游标逐批加载（§2.5「逐批加载」） |
| 列表 | **不默认选中** —— 由用户自己在列表里选 1 行 |

**接口用法**：与 Source 同一个接口 17 `POST /telemetry-hub/api/v1/rule_info/page`，只是填参不同：

| 项 | 用法 |
|---|---|
| 入参怎么填 | `environment`（未勾 Same Environment 取本区下拉、勾了取 Source 行 `ENV`）+ `startTime` / `endTime`（Target **自己的**时间）+ `ruleName`（**恒带** Source 行的 `RULENAME`）+ 勾上的 `Same X` 字段（§3.2 右列入参名）；`descTime = true`（倒排）；`cursor` 首次空串、深度检索触底后原样回传 |
| 不传的字段 | `tid` 不传（Target 不按 TID 过滤）；未勾的 `Same X` 字段不传 |
| 字段来源 | 条件字段平铺在请求体顶层；多值字段（ipaddress / serverId / eqpId / carrierId / lotId）取 Source 行对应出参值组成数组 |
| 出参怎么用 | `data.contents[]` 写入 Target 列表（§3.7）；排除 Source 行后取数；快速检索只留第一行、深度检索逐批追加；`data.cursor` 空串 = 取完 |

> 出参字段定义同 §2.4「出参字段」表（同一个接口 17），此处不复述。

### 3.7 Target Rule Info 列表

| 项 | 口径 |
|---|---|
| 形态 | 列表，回显本区 `Search` 的结果；快速检索 1 行、深度检索逐批多行 |
| 列 | 四段：恒显 14 列 → 可隐藏 3 列 → `EXEC_STATUS`（可选）→ 动态耗时列（明细见 §2.5）；**无 `Server Hang` 列** |
| 列值来源 | 同 §2.5，取接口 17 出参 `contents[]` 同名字段 |
| 行内呈现 | 同 §2.5：`CANCELRULE` 标红、多值字段首值 + 角标、耗时列单位秒 |
| 逐批加载 | 同 §2.5「逐批加载」 |
| 快速检索后 | 只有 1 行，**默认选中该行** |
| 深度检索后 | 多行，**不默认选中** —— 由用户自己选 1 行 |
| 排序 | 按 **`Start Time` 倒排**（新 → 旧），同 §3.6 |
| 选中 | **单选 1 条** —— 选中的这条即 `Target` |
| 与 Source 列表的关系 | 列设置**共用一份**、**横向滚动同步**（§2.6） |
| 与 Source 的清理联动 | Source 换选 / 取消选中 → 本列表清空（§3.5） |

### 3.8 列表下方按钮

Target 列表下方共 **3 个按钮**：

| # | 按钮 | 可用条件 | 口径 |
|---|---|---|---|
| 1 | `Export` | 列表有值 | 同 §2.7；文件名 `Target_RuleInfo_<yyyyMMddHHmmss>.xlsx`（带 **`Target_` 前缀**） |
| 2 | `Download Rule Info` | **Target 列表选中 1 行之后**、且有 `DownloadAllLog` 权限 | 对比区按钮，见 §4.1 |
| 3 | `Compare Rule Info` | **Target 列表选中 1 行之后** | 对比区按钮，见 §4.2 |

- 不设 `Rule Log` / `Full Log`。
- 列设置入口与 Source 列表**共用一份**（§2.6），不单独设。
- 因 §3.1 门禁（Source 未选中 → Target 全区禁用），这 3 个按钮在 Target 未启用时同样置灰。

---

## 四、对比区

### 4.1 Download Rule Info

| 项 | 口径 |
|---|---|
| 位置 | Target 列表下方（§3.8） |
| 可用条件 | **Target 列表选中 1 行之后**、且有 `DownloadAllLog` 权限 |
| 下载的是谁 | **Source 那条** —— 用选中 Source 行的块定位信息 |
| 交互 | 点一次 = 调一次下载接口 |

**接口用法**：`POST /telemetry-hub/api/v1/rule_info/full_log/download`（功能 1 的接口 11，本功能直接复用）

| 项 | 用法 |
|---|---|
| 入参怎么填 | `blockId` + `startTime` 两字段，均取自**选中 Source 行**的接口 17 出参（`contents[].blockId` / `contents[].startTime`，**不出列**） |
| 字段来源 | `blockId` = 块文档 `_id`；`startTime` = 块首行时间（14 位 `yyyyMMddHHmmss`），供后端定块索引 |
| 出参怎么用 | 直接下载 **`.zip` 文件流**，不走响应外壳；zip 内一个 `.log`，文件名 `<RuleName>_<StartTime 转 yyyyMMddHHmmss>.log`（如 `JOBPREPRULE_20260922154300.log`），`RuleName` / `StartTime` 由后端取自块日志 |
| 与功能 1 的关系 | 同一接口、同一产物口径；本功能只是把入参来源固定为「Source 行的出参」 |

### 4.2 Compare Rule Info

| 项 | 口径 |
|---|---|
| 位置 | Target 列表下方（§3.8） |
| 可用条件 | **Target 列表选中 1 行之后**可用 |
| 形态 | **左右比较**（形同 Beyond Compare）：**左栏恒为 Source、右栏恒为 Target** |
| 纵向分区 | **上下两个比较框** —— **上框**比**请求消息**、**下框**比**完整日志** |
| 差异标注 | **要标** —— **两个框里两侧不一样的地方都做标记**；标注粒度：**上框按 Key 行**（同一 Key 的 Source / Target 值不等即标该行）、**下框按原始日志行**（同一行号两侧内容不等即标该行）；只标值不等的行，缺值行（一侧留空）也算差异要标 |
| 首行怎么认 | 块 `blockId` 只标**到块**、标不到行；日志原文里**没有行标识字段** —— 首行只能**按标志串自己认**（`:>>L` / `:>>T`） |

> Source 与 Target 各自独立取数、各自成栏 —— 左栏全部来自 Source，右栏全部来自 Target。

**接口用法**：点 `Compare` 后，两侧各调一次 `GET /telemetry-hub/api/v1/rule_info/detail`（接口 18），游标逐批拉完各自的完整日志（`cursor = 空串` 为止）。

| 项 | 用法 |
|---|---|
| 入参怎么填 | `blockId` + `startTime` 取自**各自选中行**的接口 17 出参（左栏 = Source 行、右栏 = Target 行，**不出列**）；`cursor` 首次空串、其后该侧原样回传自己的上次出参值 |
| 字段来源 | `blockId` = 块文档 `_id`；`startTime` = 块首行时间（14 位），供后端定块索引；两侧各持一套 `cursor`，互不影响 |
| 出参怎么用 | `data.rawLogs[]` 是该块的原始日志行（一行一条），喂给上框解首行、下框逐行比对；`data.cursor` 空串 = 该侧取完 |

**上框内容**：各自日志里**自上而下第一条**含 `FwEventManager:message to process: :>>L` 或 `FwEventManager:message to process: :>>T` 的行，按 `06-附录A-块首行解析方案.md` **解成一个 KV 集合**后左右比对，见下「上框：请求 message 比对」。

**下框内容**：**首行之外的其余日志原封不动**放入下框，左右比对，见下「下框：完整日志比对」。

**上框：请求 message 比对**

| 项 | 口径 |
|---|---|
| 取哪一行 | 在**各自的日志**里，取**自上而下第一条**「包含 `FwEventManager:message to process: :>>L` 或 `FwEventManager:message to process: :>>T`」的行 —— 即该块的**首行（消息行）** |
| 怎么解析 | 按 `06-附录A-块首行解析方案.md` 解出**一个 KV 集合**（XML 形态再经该附录 §三的 XML 解析）：`:>>L` 走该附录 一 ~ 三；`:>>T` 走该附录 §四（只出 `ruleName` 一对） |
| 摆放 | **左右并排、共一张表、三列** —— ① **Key** ② **Source 中该 Key 的值** ③ **Target 中该 Key 的值** |
| 行怎么来 | 两侧的条目**按 Key 对齐后摆进同一张表**：Key 相同的**合到一行**；**只有一侧有的 Key 仍单独占一行**，另一侧的值**留空** |
| 同 Key 怎么判 | **按解析出的原 Key 名严格相等** —— **不**按别名表归一（`USER` 与 `USERID` 算两个 Key，各占一行、互相留空） |
| 摆哪些键 | **解析出多少摆多少** —— 含动态键条目（`04` §7.4 样例 A 里的 `FPB08765`、`A672780` 这类，键本身是业务对象 ID）；它们**留在 KV 集合里**，只是不入块文档（`06-附录A` §〇） |
| 行序 | **按 Key 名的字典序**排 |

**XML 形态那一侧**（`06-附录A` 里 `K = XMLDATA` 的情形）

| 项 | 口径 |
|---|---|
| 摆什么 | **只保留 XML 数据** —— `msgTag` / `ruleName` / `XMLDATA` 这些 KV **一概不摆** |
| 怎么换行 | XML 格式化后**每个标签各占一行**：**开标签一行、闭标签一行**（`<msg>` 一行、`</msg>` 一行） |
| 列结构 | **三列，同 KV 形态** —— ① **标签名** ② **Source 中该标签的值** ③ **Target 中该标签的值** |
| 行怎么来 | **按标签名对**：同名标签合到一行；只有一侧有的标签仍单独占一行、另一侧留空 |
| 结构行 | **不带值的结构行照占一行**（`<msg>`、`<msgHeader>`、`</msgHeader>`、`</msgBody>`、`</msg>` 这些），第二、三列留空 |
| 值挂哪行 | 值填在**开标签那一行**（`<txId>` 行填值，紧跟的 `</txId>` 行只作结构） |

**两侧形态**：同一个 Rule 的两条日志**一般同为一种形态**（要么都 XML、要么都 KV）—— **不另设混合形态的对齐规则**。

> **本节的解析在 UI 端自己实现** —— 复用 `06-附录A-块首行解析方案.md` 的**同一套算法**（该附录本就写明两端一致：派生层建块时跑、前端拉回块首行后复盘时跑），**不是**调用派生层拿解析结果。前端照该附录自己跑一遍，产出与派生层一致的 KV 集合，故本节不另立解析口径。

**下框：完整日志比对**

| 项 | 口径 |
|---|---|
| 文本框 | 左右两个，都复用统一的日志文本框呈现（按行原文、长行自动换行） |
| 左右栏 | **左 = Source、右 = Target** |
| 初始加载 | 打开后两侧各自拉第一页（`detail` 首次调用：`cursor` 空串） |
| 游标 | **两侧各自独立** —— 各自持有自己的 `cursor`，互不影响 |
| 滚动 | **联动滚动** —— 按**滚动偏移同步**：一侧滚多少，另一侧跟同样偏移；短的一侧先到底就停在底、长的一侧继续跟着 |
| 行怎么对 | **行号逐行对** —— 第 N 行对第 N 行；两侧行数不一致时，短的一侧**留空行补齐** |
| 行号怎么算 | **按原始日志行算** —— 长行折行只影响视觉、**不算新行**；行号列与差异标注都按**原始行号**对齐 |
| 触发时机 | **提前预取** —— 距已加载内容的末位**还剩约 20 行**（按原始行计）即触发拉下一页 |
| 触发后拉谁 | **不看是谁触发的** —— 检查两侧上一轮的 `cursor`：为**非空串**的都要继续拉下一页；为**空串**的不再拉 |
| 例 1 | Source 先滚到底，此时两侧上一轮 `cursor` 都非空 → **两侧各调一次接口**，各追加一批 |
| 例 2 | Target 滚到底但 Target 已完成（`cursor = 空串`），Source 未完成 → **只拉 Source** |
| 追加方式 | 新拉回的日志**追加到各自文本框的尾部**，不覆盖、不重排 |
| 终止 | **两侧 `cursor = 空串`** 后，再滚到底不再触发 |
| 重开 / 换选 | **清空重取** —— 换选 `Source` 或 `Target` 行、或再点一次 `Compare` 时，两侧已加载内容清空、游标复位，**都从第一页重新拉** |
| 同步的解除 | 一旦某一侧 `cursor = 空串` **且已滚到底**，**即解开偏移同步** —— 之后两侧各自滚动、互不影响（本次对比内不再恢复；换选 / 重开走「清空重取」） |

---

## 五、接口

### 5.0 接口总表与全局约定

**服务归属**：本章 3 条业务接口全部在 **`telemetry-hub`** 服务下。下表路径是**服务内注册路径**（均以 `/api` 开头）；**前端调用时一律在前面加 `/telemetry-hub` 前缀**，网关转发时去掉。接口的入参用法与出参去向已写在各使用处（§2.4 / §3.6 / §4.1 / §4.2），本章只列总表与全局约定，不复刻逻辑与出入参明细。

| # | 服务内路径 | 方法 | 用途 | 使用处 |
|---|---|---|---|---|
| 17 | `/api/v1/rule_info/page` | `POST` | Source / Target 的 `Search`（块索引，`cursor` 游标逐批取） | §2.4 / §3.6 |
| 18 | `/api/v1/rule_info/detail` | `GET` | Compare 两侧各自逐批拉日志（`cursor` 游标逐批取） | §4.2 |
| 11 | `/api/v1/rule_info/full_log/download` | `POST` | Download Rule Info 下载 Rule 日志（有 `DownloadAllLog` 权限可调用）；复用功能 1 的接口 11 | §4.1 |

> **编号说明**：17 / 18 为本功能编号（接续功能 1 的 7~11、功能 3 的 12~13，暂定待后端确认）；11 号沿用功能 1 编号，不另编号。
>
> **Misc 候选接口不在本章定义**：`sys_misc/env/list`、`sys_misc/lock_object/list`、`sys_misc/call_sys/list` 归模块 5 `System Misc`（`FvMisc`，权威 `模块5-系统管理/02-System Misc.md` §4.4），本篇只在控件处（§2.2 / §3.3 / §2.5 列设置）标注调用 URL、**只消费不复刻规格**；接口异常时下拉为空、不阻断页面其他部分。

**全局约定**（引用既有后端设计，本篇不另立）

| 项 | 约定 | 来源 |
|---|---|---|
| 时间格式与还原 | 各接口入参 `startTime` / `endTime` 一律 `yyyyMMddHHmmss`（14 位）；入参只给到分钟（缺秒）时秒位补 `00` 归一后再用；凡用于比对、定索引、查询打点前先还原为时间类型 | 本篇 §2.3 |
| 响应外壳 | 17 / 18 号 REST 统一走全局响应包 `code` / `success` / `errMsg` / `data` / `txId`，业务数据放 `data`；成功 `code = OK`、`success` 输出 `0` / `1`；业务类失败 HTTP 恒 200。**11 号下载成功为文件流、不走外壳**，仅错误时走外壳 | 模块6/05 §1.4 |
| 逐批加载 | 17 / 18 号均按 `cursor` 游标逐批取（非页码），`data.cursor` 空串 = 取完；前端只原样回传、不解析 | 本篇 §2.5 |
| 对象命名 | 入参 `Ro`、出参 `Dto` | 模块6/05 §1.6 |
| 定位键 | 块按 `blockId` 定位（值 = 块文档 `_id`），取自 17 号出参 `contents[].blockId`，**不出列**；18 / 11 号另需同行 `startTime`（定块索引），18 号再加 `cursor`（翻页） | 本篇 §4 |
