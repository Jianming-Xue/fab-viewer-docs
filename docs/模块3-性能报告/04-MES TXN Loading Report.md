# 功能 4 · MES TXN Loading Report

| 项 | 内容 |
|---|---|
| 模块 | 模块 3 · 性能报告 |
| 使用者 | IT 运维 |
| 状态 | **定稿**（v1.0.0） |

**入口**：**`performance-report` 模块 → 一级菜单 `Performance Report`（性能报告）→ 本页 `MES TXN Loading Report`**；权限＝**仅菜单级（功能级）** —— 全页无其他控件权限点（同功能1 / 功能3）。

> 字段与取值一律以 `04-后台链路与数据模型.md` 与模块4 `01-COMM_R定时解析.md` 为准；本文只记「哪个条件触发、图怎么出」。comm 索引字段（`ENV` / `LOG_TIME` / `HOSTIP` / `COMM_R_TYPE` / `SOURCE_REQ`）口径见模块4 §4.2。

---

## 一、功能定位

| 项 | 内容 |
|---|---|
| 干什么 | 按条件把 COMM 解析出的**请求 Transaction** 展开成**折线图**：看某环境下各请求来源（SOURCE_REQ）的请求数量随时间的变化趋势 |
| 页面布局 | 自上而下：**Search 卡片（固定顶部）** → **Chart 图区**（按环境分图，选中环境一张折线图） |
| 报告对象 | **一个环境一张图**；横轴＝时间、纵轴＝请求数量；折线按 SOURCE_REQ 分 |
| 本版范围 | **只看数量趋势**；精确到秒、不保留毫秒；处理耗时暂不做 |
| 数据来源 | 后端查 **comm 索引** `mes-log-comm-*`，过滤 XML/API2 + SOURCE_REQ 非空，按秒聚合出 `{time, countBySource}`（§四 / §五） |
| 与 03 的区别 | 03 按 **Host IP** 分多张柱状图、数据来自块索引、跨度 ≤ 2 天；本页按**环境**分图（一次一张）、折线按 SOURCE_REQ 分、数据来自 comm 索引、跨度 ≤ 30 天 |

### 1.1 菜单位置与权限

| 项 | 内容 |
|---|---|
| 前端模块 | **`performance-report`** |
| 一级菜单 | **`Performance Report`**（性能报告） |
| 本页 | **`MES TXN Loading Report`** |
| 权限方式 | **仅菜单级（功能级）** —— 有菜单权限才可进入、使用本页；全页无其他控件权限点（同功能1 / 功能3） |

---

## 二、Search 卡片

### 2.1 构成与排布

- 共 **3 项 + 1 个按钮**，平铺一行：开始时间、结束时间、Environment、`Search`
- **3 项全必选**，其中 Environment 为**单选**（选了只看那一个环境，不提供"全部环境"选项）
- 卡片**固定在最上方，不随页面纵向滚动**（同功能3）

### 2.2 检索条件（3 项，全必选）

| # | 控件 | 必填 | 取值来源 | 过滤 comm 索引字段 | 匹配方式 |
|---|---|---|---|---|---|
| 1 | 开始时间 | **是** | 时间选择器 | `LOG_TIME` | 区间下界（闭区间） |
| 2 | 结束时间 | **是** | 时间选择器 | `LOG_TIME` | 区间上界（闭区间） |
| 3 | Environment | **是（单选）** | 下拉，同功能1接口（§2.3） | `ENV` | 等值（term） |

> 时间卡的是 comm 文档的 **`LOG_TIME`**（请求发生时刻，毫秒精度，聚合时截断到秒），不是行 offset 时间。

### 2.3 下拉候选来源

Environment 下拉**与功能1使用相同接口**（Misc，本功能只消费、不复刻规格）：

| 控件 | 接口 |
|---|---|
| Environment | `GET /telemetry-hub/api/v1/sys_misc/env/list` |

> 接口异常时下拉为空、不阻断页面其他部分；权威定义见模块5 `02-System Misc.md` §4.4。

### 2.4 时间细则

| 项 | 口径 |
|---|---|
| 过滤 | `开始时间 ≤ LOG_TIME ≤ 结束时间`（闭区间）；源值为毫秒，比较用原始精度，画点时再截断到秒 |
| 跨度 | **≤ 30 天**（`开始时间 ≤ 结束时间` 且差值不超过 30 天） |
| 传参格式 | `yyyyMMddHHmmss`（14 位），**前端传参时秒位带 `00`**（界面给到分钟），后端不补秒（§5.1） |
| 初始值 | 结束时间 = **当前时刻**；开始时间 = **当前时刻 − 1 小时**（同功能1 / 功能3） |

### 2.5 Search

| 项 | 口径 |
|---|---|
| 前置校验 | 3 项任一为空、或时间不合法 / 跨度 > 30 天 → 拦住，不发请求 |
| 触发 | 点一次 `Search` → 调接口 A 取回全量数据（不设游标，§5.0）→ 渲染 1 张折线图（选中环境） |

---

## 三、Chart 图区

### 3.1 分图规则

| 项 | 口径 |
|---|---|
| 分图依据 | 按 **Environment** 分图——但由于 Environment 必选单选，**一次查询出 1 张图**（选中环境的） |
| 图类型 | **折线图**：横轴＝**时间**，纵轴＝**请求数量** |
| 折线系列 | **每个非空 SOURCE_REQ 一条线** + **`ALL` 一条**（全部来源合计）；SOURCE_REQ 是开放集合，系列按数据里实际出现的值动态生成，不写死 |
| 图标题 | **`环境名 + TXN Loading`**（如 `PIRUN TXN Loading`） |
| 保存图片 | **图支持保存为图片**（带下载入口，同功能3；本页只一张图、一个下载入口） |
| 数据范围图例 | 图例标出各 SOURCE_REQ 值；`ALL` 恒在 |

> 空白 SOURCE_REQ（REPLY 族 / 解析留空）已在后端过滤，不进图、不占series（§四）。

### 3.2 折线的生成（前端）

| 项 | 口径 |
|---|---|
| 原始数据 | 后端给 `countBySource[] = [{ sourceReq, count }]`，按秒给出（§5.1） |
| 分桶 | 前端按当前时间粒度（interval）把秒级数据聚合成点；每个 SOURCE_REQ 一条序列、`ALL` 一条序列 |
| 空桶补 0 | 无请求的时段补 `count = 0` 的点，保持横轴时间连续 |
| 默认态 | 横轴 = Start~End 全范围均匀铺满、不滚动 |
| 精度 | 点按秒聚合即可（**毫秒截断到秒**），只为看趋势、不追求毫秒级精度 |

### 3.3 横轴缩放

**支持横轴缩放，与功能3完全一致**（看趋势为主，纯前端算、不发请求）：

| # | 项 | 口径 |
|---|---|---|
| 1 | 触发方式 | **框选放大**——在图上框选一段时间 → 横轴缩到该区间 |
| 2 | 放大后粒度 | **前端按当前屏幕容纳的时间范围自动调整**（让点数落在可读范围），不写死档位 |
| 3 | 横向滚动 | 放大后出现横向滚动条，拖动时粒度随当前可见范围实时重算 |
| 4 | 逐级回退 | 保留放大层级，每次放大记一级、可逐级退回 |
| 5 | 一键重置 | 提供"重置"回到全览（Start~End 全范围） |
| 6 | 数据 / 请求 | 缩放纯前端算、**不发请求**（后端数据不变） |

---

## 四、前后端职责（聚合口径）

| 方 | 职责 |
|---|---|
| **后端** | 调**公共查询层**（功能5 §5.0.1，`rcvOnly` 固定 `true`）拿最细 `cells[IP+秒+来源]` → **`ipaddress` 累加掉**、按 `秒 + 来源` 上卷 → 出 `{time, countBySource[]}` + `ALL`（§5.1）；**只做这一层上卷，不再往上分桶** |
| **前端** | 拿秒级 `{time, countBySource[]}` → 按 interval 分桶 → 空桶补 0 → 画折线（每个 SOURCE_REQ 一条 + ALL）；缩放 / 分桶 / 精细化全是前端算、无请求 |

**点口径精确表述**：某环境 + 某秒（`LOG_TIME` 毫秒截断到秒）+ 某 SOURCE_REQ 的请求数 = 该秒**跨所有 IP** 的 comm 文档数（每行一篇 comm 文档计一次）。IP 只是中间聚合维度，不用于分线、不用于分点。

---

## 五、接口

### 5.0 接口总表与全局约定

本功能**只定新增接口 1 个**（复用接口不进总表、不复刻规格 —— Environment 下拉候选见 §2.3 调用点）。

**服务归属**：`telemetry-hub`（同功能1 / 功能3）。路径为服务内注册路径（`/api` 开头）；前端调用加 `/telemetry-hub` 前缀，网关转发时去掉。

> 以下 URL / 方法 / Ro / Dto 命名与字段类型是前端按界面规格给出的「建议设计」，供后端参考；后端实现以此为准。

| # | 服务内路径 | 方法 | 用途 | 调用时机 | 详细规格 |
|---|---|---|---|---|---|
| A | `/api/v1/txn_loading/chart` | `POST` | 按 ENV + 秒 + SOURCE_REQ 聚合的请求数时序数据（**不设游标、一次性返回**） | 点 `Search` | §5.1 |

> **底层共用**：本接口的取数 + 过滤 + 最细计数调用功能5的**公共查询层**（`05-MES TXN Loading Balance Report.md` §5.0.1，`rcvOnly` 固定传 `true`）；公共层规格不在此复述，本接口只写「怎么调 + 怎么上卷」（§5.1）。对外接口仍各自独立。

**全局约定**（引用既有后端设计，本篇不另立）

| 项 | 约定 | 来源 |
|---|---|---|
| 时间格式 | 入参 `startTime` / `endTime` 一律 `yyyyMMddHHmmss`（14 位），**前端传时已带 `00`，后端不补秒** | 本篇 §2.4 |
| 分页 / 批数 | **对外单批**：点一次 `Search` 一次性返回全量，**不设游标**；**后端内部按批取数**：每批 500（同功能1 / 功能3 `FvFetchCursorDocumentTxn` 口径），后端自己循环取完再聚合出参，批数不暴露给前端。数据量由「≤ 30 天跨度」兜底 | 功能5 §5.0.1 公共查询层 |
| 响应外壳 | REST 统一走 `code` / `success` / `errMsg` / `data` / `txId`，业务数据放 `data` | 模块6/05 §1.4 |
| 对象命名 | 入参 `QueryMESTxnLoadingRo`、出参 `MESTxnLoadingDto` | 本篇 §5.1 / 模块6/05 §1.6 |

### 5.1 接口 A · `txn_loading/chart`

**URL / 方法**：`POST /api/v1/txn_loading/chart`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Search`（3 项必选齐全、校验通过后一次性取全量）。

**入参**（`QueryMESTxnLoadingRo`，条件平铺顶层）

| 字段 | 类型 | 必填 | 比对字段（comm 索引） | 说明 |
|---|---|---|---|---|
| `environment` | string | 是 | `ENV`（term） | Environment（单选） |
| `startTime` / `endTime` | string | 是 | `LOG_TIME`（range 闭区间） | `yyyyMMddHHmmss`，前端传时带 `00`；跨度 ≤ 30 天 |

```json
{
  "environment": "PIRUN",
  "startTime": "20260922154300",
  "endTime": "20261022154300"
}
```

**出参**：全局响应包 `data` = `MESTxnLoadingDto`

| 出参字段 | 类型 | 来源 / 算法（comm 索引） | 说明 |
|---|---|---|---|
| `environment` | string | 入参回显 | 本次查询的环境 |
| `points[]` | object[] | 按 `秒级 LOG_TIME` 分组 | 秒级时序，元素 `MESTxnLoadingPointDto`，按 time 升序 |

`points[]` 元素 `MESTxnLoadingPointDto`（一行 = 一个秒点）：

| 字段 | 类型 | 来源 / 算法（comm 索引） | 说明 |
|---|---|---|---|
| `time` | string | `LOG_TIME` 毫秒截断到秒 | 秒级时刻（`yyyyMMddHHmmss`） |
| `countBySource[]` | object[] | 按 `SOURCE_REQ` 分组计数、累加掉 `HOSTIP` | 元素 `{ sourceReq, count }`；`sourceReq` = SOURCE_REQ 值（或 `ALL`），`count` = 该来源该秒跨所有 IP 的请求数 |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "environment": "PIRUN",
    "points": [
      {
        "time": "20260922154300",
        "countBySource": [
          { "sourceReq": "EAP", "count": 8 },
          { "sourceReq": "MCS", "count": 3 },
          { "sourceReq": "ALL", "count": 11 }
        ]
      },
      {
        "time": "20260922154301",
        "countBySource": [
          { "sourceReq": "EAP", "count": 5 },
          { "sourceReq": "ALL", "count": 5 }
        ]
      }
    ]
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**

1. **校验入参**：`startTime` / `endTime` 还原为时间、校验 `startTime ≤ endTime` 且跨度 ≤ 30 天（与公共层同口径，接口层先挡一道）；不满足 ⇒ `ParameterInvalid`。
2. **调公共查询层**（功能5 `05-MES TXN Loading Balance Report.md` §5.0.1）：以 `environment` / `startTime` / `endTime` 调用，**`rcvOnly` 固定传 `true`**（本页恒定只算 XML/API2 外部请求、排除 REPLY）——取回最细粒度 `cells[]{ipaddress, time, sourceReq, count}`。前置校验、定索引（跨月展开）、按批取数（每批 500）、过滤分流、最细计数都在公共层完成，本篇不复述。
3. **按来源上卷**：把 `cells[]` 按 `time`（秒）+ `sourceReq` 分组、对 `count` 求和（**`ipaddress` 这一维被累加掉**）→ 每个秒点出 `countBySource[{sourceReq, count}]`，并合计出 `ALL`；**不再往上分桶**（分桶交前端）。
4. **组装出参**：`points[]` = 秒级 `{time, countBySource}`（按 time 升序），**一次性单批返回**（不设游标）。

> 一行 comm 文档按其 `LOG_TIME` 计一次请求；`rcvOnly = true` 下 `SOURCE_REQ` 空白的行（REPLY / 解析留空）在公共层第 3 步就被过滤，不进 `cells[]`、不参与上卷。
> 比对方式（`term` / `terms` / `range` / `exists`）由公共查询层按字段类型落地，本篇只列「入参 ↔ comm 索引字段」对应关系。
> 出参 `ALL` 为后端合计项、不来自某个具体 SOURCE_REQ 值；前端画 `ALL` 线时直接取该值，不再自行求和。

> **共用说明**：本页与功能5共用同一套取数 + 过滤 + 最细计数逻辑（公共层完整规格见功能5 §5.0.1）。两页对外接口各自独立（不同 URL / Ro / Dto），只有公共层这一段后端内部逻辑共用；差异只在最后上卷方向——04 按来源、05 按 IP。

---
