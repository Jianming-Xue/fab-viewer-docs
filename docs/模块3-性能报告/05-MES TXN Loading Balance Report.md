# 功能 5 · MES TXN Loading Balance Report

| 项 | 内容 |
|---|---|
| 模块 | 模块 3 · 性能报告 |
| 使用者 | IT 运维 |
| 状态 | **定稿**（v1.0.0） |

**入口**：**`performance-report` 模块 → 一级菜单 `Performance Report`（性能报告）→ 本页 `MES TXN Loading Balance Report`**；权限＝**仅菜单级（功能级）** —— 全页无其他控件权限点（同功能1 / 3 / 4）。

> 字段与取值一律以 `04-后台链路与数据模型.md` 与模块4 `01-COMM_R定时解析.md` 为准；本文只记「哪个条件触发、图怎么出」。comm 索引字段（`ENV` / `LOG_TIME` / `HOSTIP` / `COMM_R_TYPE` / `SOURCE_REQ`）口径见模块4 §4.2。

---

## 一、功能定位

| 项 | 内容 |
|---|---|
| 干什么 | 按条件把 COMM 解析出的请求**按 IP 拆开成折线图**：看某环境下每个 AP（IP）的请求总数量随时间变化，找出哪个 AP 请求量增多、是否均衡 |
| 页面布局 | 自上而下：**Search 卡片（固定顶部）** → **Chart 图区**（按环境分图，选中环境一张折线图） |
| 报告对象 | **一个环境一张图**；横轴＝时间、纵轴＝该 IP 的请求总数量；**一条折线 = 一个 IP** |
| 本版范围 | **只看数量趋势**、秒级聚合（毫秒截断到秒）；处理耗时暂不做 |
| 数据来源 | 后端查 **comm 索引** `mes-log-comm-*`，按 RCV Only 开关定数据范围，按 `HOSTIP` + 秒聚合出 `{ipaddress, points[{time, count}]}`（§四 / §五） |
| 与 04 的区别 | 04＝**按来源分线**（每个 SOURCE_REQ 一条 + ALL），看「谁在什么时候发请求」；本页＝**按 IP 分线**（每个 HOSTIP 一条、来源被累加掉），看「哪个 AP 负载高、怎么分配」。本页多一个 **RCV Only 开关**控制是否含 REPLY；04 恒定排除 REPLY |

### 1.1 菜单位置与权限

| 项 | 内容 |
|---|---|
| 前端模块 | **`performance-report`** |
| 一级菜单 | **`Performance Report`**（性能报告） |
| 本页 | **`MES TXN Loading Balance Report`** |
| 权限方式 | **仅菜单级（功能级）** —— 有菜单权限才可进入、使用本页；全页无其他控件权限点（同功能1 / 3 / 4） |

---

## 二、Search 卡片

### 2.1 构成与排布

- 共 **3 项必填 + 2 个下拉 + 1 个开关 + 1 个按钮**：开始时间、结束时间、Environment、**Chart Type**、**Scale**、**RCV Only**、`Search`（Chart Type / Scale / 开关有默认值，§2.2）
- **时间 2 项 + Environment 必选**，Environment 为**单选**（选了只看那一个环境，不提供"全部环境"选项）
- 卡片**固定在最上方，不随页面纵向滚动**（同功能3 / 4）

### 2.2 检索条件

| # | 控件 | 必填 | 取值来源 | 过滤 comm 索引字段 | 匹配方式 |
|---|---|---|---|---|---|
| 1 | 开始时间 | **是** | 时间选择器 | `LOG_TIME` | 区间下界（闭区间） |
| 2 | 结束时间 | **是** | 时间选择器 | `LOG_TIME` | 区间上界（闭区间） |
| 3 | Environment | **是（单选）** | 下拉，同功能1接口（§2.3） | `ENV` | 等值（term） |
| 4 | **Chart Type** | 否 | 下拉，前端固定枚举：**折线图 / 柱状图**，默认**折线图** | —（纯展示，不过滤） | 切整张图画法（§2.3.1） |
| 5 | **Scale** | 否 | 下拉，前端固定枚举：**秒 / 分钟**，默认**秒** | —（前端分桶，不过滤） | 定点的聚合粒度（§2.3.2） |
| 6 | **RCV Only** | 否（开关） | **checkbox / toggle**，默认**开** | `COMM_R_TYPE`（见 §2.4） | 决定数据范围 |

> 时间卡的是 comm 文档的 **`LOG_TIME`**（请求发生时刻，毫秒精度，聚合时截断到秒），不是行 offset 时间。
> **Chart Type / Scale 只影响前端呈现与分桶，不过滤索引、不进接口入参**；只有 RCV Only 改变后端查询范围。

### 2.3 下拉候选来源

Environment 下拉**与功能1使用相同接口**（Misc，本功能只消费、不复刻规格）：

| 控件 | 接口 |
|---|---|
| Environment | `GET /telemetry-hub/api/v1/sys_misc/env/list` |

> 接口异常时下拉为空、不阻断页面其他部分；权威定义见模块5 `02-System Misc.md` §4.4。

> **Chart Type / Scale 两个下拉不走接口**——候选是前端写死的枚举（见 §2.3.1 / §2.3.2），与 Environment 走 Misc 接口的性质不同。

### 2.3.1 Chart Type 下拉

| 项 | 口径 |
|---|---|
| 候选 | **折线图**（默认）/ **柱状图**（前端写死两值） |
| 作用 | 只切整张图的**渲染形态**——折线 or 柱状，不改数据结构、不改分线方式（仍一个 IP 一条序列、横轴时间、纵轴请求数） |
| 柱状图画法 | 横轴＝时间点、每个 IP 一组柱（同 03 的柱状呈现，只是本页按 IP 分系列而非按图分） |
| 生效层 | **纯前端**——两种 Chart Type 吃同一份出参（§5.1），切 Chart Type 不发请求 |

### 2.3.2 Scale 下拉（点聚合粒度）

| 项 | 口径 |
|---|---|
| 候选 | **秒**（默认，同 04）/ **分钟**（前端写死两值） |
| 秒维度 | 同一 IP 上的请求**按同一秒**统计（`LOG_TIME` 毫秒截断到秒） |
| 分钟维度 | 同一 IP 上的请求**按同一分钟**统计到一起（秒级数据再向上聚合成分钟点） |
| 生效层 | **前端分桶**——后端仍出秒级 `{time, count}` 不变，前端按 Scale 把秒级点聚合成秒点 / 分钟点；**scale 不进接口入参、后端不感知** |
| 与横轴缩放关系 | Scale 定「点的粒度」（秒/分钟），横轴缩放定「可见时间范围」（§3.3）；两者都是前端算，叠加生效 |

### 2.4 RCV Only 开关口径（本页核心）

开关**直接决定查哪些行**，不是前端过滤：

| 开关 | 含义 | 数据范围（`COMM_R_TYPE`） | `SOURCE_REQ` 过滤 |
|---|---|---|---|
| **开（默认）** | RCV Only ＝只看**外部请求**（收到的请求 Transaction） | 只算 `XML` + `API2` | 非空（这两类必有来源）；与功能4一致 |
| **关** | 算**全部**（外部请求 + 本系统发出后收到的回复） | 算 `XML` + `API2` + `REPLY` | **不加 SOURCE_REQ 非空过滤**——否则 REPLY（来源空白）会被排除、开关失效 |

> **默认值＝开**：与功能4口径一致（04 恒定排除 REPLY），本页默认也只看外部请求；用户主动关掉才把 REPLY 计入。

### 2.5 时间细则

| 项 | 口径 |
|---|---|
| 过滤 | `开始时间 ≤ LOG_TIME ≤ 结束时间`（闭区间）；源值为毫秒，比较用原始精度，画点时再截断到秒 |
| 跨度 | **≤ 30 天**（同功能4）；`开始时间 ≤ 结束时间` 且差值不超过 30 天 |
| 传参格式 | `yyyyMMddHHmmss`（14 位），**前端传参时秒位带 `00`**（界面给到分钟），后端不补秒（§5.1） |
| 初始值 | 结束时间 = **当前时刻**；开始时间 = **当前时刻 − 1 小时**（同功能1 / 3 / 4） |

### 2.6 Search

| 项 | 口径 |
|---|---|
| 前置校验 | 3 项必选任一为空、或时间不合法 / 跨度 > 30 天 → 拦住，不发请求；RCV Only / Chart Type / Scale 均不参与校验 |
| 触发 | 点一次 `Search` → 调接口 A 取回全量数据（不设游标，§5.0）→ 渲染 1 张图（选中环境、按 Chart Type 画）。**只有 RCV Only 开关改变后端数据范围，切换后需重新点 `Search` 才生效**；**Chart Type / Scale 纯前端即时切换、不需重新 Search** |

---

## 三、Chart 图区

### 3.1 分图规则

| 项 | 口径 |
|---|---|
| 分图依据 | 按 **Environment** 分图——但由于 Environment 必选单选，**一次查询出 1 张图**（选中环境的） |
| 图类型 | 由搜索区**Chart Type**下拉决定：**折线图**（默认）/ **柱状图**；横轴＝**时间**，纵轴＝**请求数量**（§2.3.1） |
| 序列 | **每个 IP（AP）一条序列**——搜索结果里有几个 `HOSTIP` 就几条；Chart Type 为折线时画线、为柱状时画一组柱，按 IP 动态生成、不写死 |
| 图标题 | **`环境名 + AP Loading Balance`**（如 `PIRUN AP Loading Balance`） |
| 保存图片 | **图支持保存为图片**（带下载入口，同功能3 / 4；本页只一张图、一个下载入口） |
| 图例 | 图例标出各 IP 地址（AP） |

> 本页**不复刻 SOURCE_REQ 分线**（那是功能4）——每条 IP 序列的点是该 IP 所有来源合计后的数量。

### 3.2 序列的生成（前端）

| 项 | 口径 |
|---|---|
| 原始数据 | 后端给 `hosts[] = [{ ipaddress, points[{time, count}] }]`（§5.1），秒级点 |
| 按 Scale 聚合点 | 前端按搜索区 **Scale** 下拉定粒度（§2.3.2）：**秒**＝直接用秒级点；**分钟**＝把同一 IP 同一分钟的秒级点 count 求和成一个分钟点 |
| 再按 interval 分桶 | 在 Scale 粒度之上，按当前横轴可见时间粒度（interval）把点聚合到可读密度；每个 IP 一条序列 |
| 空桶补 0 | 无请求的时段补 `count = 0` 的点，保持横轴时间连续 |
| 默认态 | 横轴 = Start~End 全范围均匀铺满、不滚动；Scale = 秒 |
| 精度 | 后端出秒级点（毫秒截断到秒），Scale = 分钟时前端再向上聚合；只为看趋势、不追求毫秒级精度 |

### 3.3 横轴缩放

**支持横轴缩放，与功能3 / 4完全一致**（看趋势为主，纯前端算、不发请求）：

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
| **后端** | 调**公共查询层**（§5.0.1，`rcvOnly` 透传、含 RCV Only 分流）拿最细 `cells[IP+秒+来源]` → 按 `ipaddress` + 秒上卷、**`sourceReq` 累加掉** → 出 `{ipaddress, points[{time, count}]}`（§5.1）；**只做这一层上卷、不再往上分桶**；**不感知 Chart Type / Scale** |
| **前端** | 拿秒级 `{ipaddress, points}` → 按 **Scale** 聚合点（秒直接用 / 分钟求和，§2.3.2）→ 按 interval 分桶 → 空桶补 0 → 按**Chart Type**画（折线 / 柱状，每个 IP 一序列）；Chart Type 切换 / Scale / 缩放 / 分桶 / 精细化全是前端算、无请求 |

**点口径精确表述**：某环境 + 某个 IP + 某秒（`LOG_TIME` 毫秒截断到秒）的请求数 = 该 IP 该秒的 comm 文档数（**所有 SOURCE_REQ 合计**；是否含 REPLY 由 RCV Only 开关定）。IP 在本页是折线维度（功能4里它是被累加掉的中间维度）。**Scale = 分钟时，分钟点 = 该 IP 该分钟内各秒 count 之和（前端聚合）**。

---

## 五、接口

### 5.0 接口总表与全局约定

本功能**只定新增接口 1 个**（复用接口不进总表、不复刻规格 —— Environment 下拉候选见 §2.3 调用点）。

**服务归属**：`telemetry-hub`（同功能1 / 3 / 4）。路径为服务内注册路径（`/api` 开头）；前端调用加 `/telemetry-hub` 前缀，网关转发时去掉。

> 以下 URL / 方法 / Ro / Dto 命名与字段类型是前端按界面规格给出的「建议设计」，供后端参考；后端实现以此为准。

| # | 服务内路径 | 方法 | 用途 | 调用时机 | 详细规格 |
|---|---|---|---|---|---|
| A | `/api/v1/txn_loading_balance/chart` | `POST` | 按 IP + 秒聚合的请求数时序数据（**不设游标、一次性返回**；RCV Only 决定数据范围） | 点 `Search` | §5.1 |

**全局约定**（引用既有后端设计，本篇不另立）

| 项 | 约定 | 来源 |
|---|---|---|
| 时间格式 | 入参 `startTime` / `endTime` 一律 `yyyyMMddHHmmss`（14 位），**前端传时已带 `00`，后端不补秒** | 本篇 §2.5 |
| 分页 / 批数 | **对外单批**：点一次 `Search` 一次性返回全量，**不设游标**；**后端内部按批取数**：每批 500（同功能1 / 3 / 4 `FvFetchCursorDocumentTxn` 口径），后端自己循环取完再聚合出参，批数不暴露给前端。数据量由「≤ 30 天跨度」兜底 | 本篇 §5.0.1 公共查询层 |
| 响应外壳 | REST 统一走 `code` / `success` / `errMsg` / `data` / `txId`，业务数据放 `data` | 模块6/05 §1.4 |
| 对象命名 | 入参 `QueryMESTxnLoadingBalanceRo`、出参 `MESTxnLoadingBalanceDto` | 本篇 §5.1 / 模块6/05 §1.6 |

### 5.0.1 公共查询层（与功能4共用）

功能4（`txn_loading/chart`）与本接口（`txn_loading_balance/chart`）读同一份 comm 索引，**取数、过滤、初聚合完全一致，只有最后一层上卷方向不同**（04 按来源、本页按 IP）。这一段抽为**后端内部公共查询层**（建议名 `CommTxnLoadingCells`，以后端实现为准），两接口共用、各取所需。

> **性质**：公共层是**后端内部方法，不对外暴露 HTTP 接口**——没有独立 URL / Ro / Dto，不进 §5.0 接口总表；对外仍是 04 / 05 各自那一个接口。`rcvOnly` 是唯一让公共层产出不同的开关：功能4 **固定传 `true`**，本页透传前端入参。

**入参**（条件平铺）

| 字段 | 类型 | 必填 | 比对字段（comm 索引） | 说明 |
|---|---|---|---|---|
| `environment` | string | 是 | `ENV`（term） | 调用方传入（04 / 05 都来自各自接口入参） |
| `startTime` / `endTime` | string | 是 | `LOG_TIME`（range 闭区间） | `yyyyMMddHHmmss`（14 位，前端已带 `00`，后端不补秒），跨度 ≤ 30 天 |
| `rcvOnly` | boolean | **是** | `COMM_R_TYPE` / `SOURCE_REQ` | 过滤分流开关：`true`＝只算 XML/API2 且来源非空；`false`＝三类全算（含 REPLY 空来源）。分流口径见 §2.4 |

**出参**：最细粒度计数集 `cells[]`，元素 `{ ipaddress, time, sourceReq, count }`

| 字段 | 类型 | 来源 / 算法（comm 索引） | 说明 |
|---|---|---|---|
| `ipaddress` | string | `HOSTIP` | IP（AP）地址 |
| `time` | string | `LOG_TIME` 毫秒截断到秒 | 秒级时刻（`yyyyMMddHHmmss`） |
| `sourceReq` | string | `SOURCE_REQ` | 来源值；`rcvOnly = false` 时 REPLY 行此处为**空字符串** |
| `count` | long | 按三维分组计数 | 该 `IP + 秒 + 来源` 的 comm 文档数 |

**步骤（By Step，后端内部）**

1. **前置校验**：时间还原（前端已带 `00`，后端不补秒）；校验 `startTime ≤ endTime` 且跨度 ≤ 30 天；不满足 ⇒ `ParameterInvalid`，不查库。
2. **定 comm 索引**：两端年月生成 `mes-log-comm-{yyyy.MM}`，**跨月按区间展开**（最多 2 个月），一次查多个索引。
3. **按批取数 + 分流过滤**：`ENV`（term）+ `LOG_TIME` 闭区间打点，再按 `rcvOnly` 分流——
   - `true`：`COMM_R_TYPE ∈ {XML, API2}`（terms）+ `SOURCE_REQ` 存在且非空（exists）；
   - `false`：**不按 `COMM_R_TYPE` 过滤、也不加 `SOURCE_REQ` 非空过滤**（三类全算，含 REPLY 空来源行）。
   
   **每批 500**（同功能1 / 3 / 4 `FvFetchCursorDocumentTxn` 口径），循环取完所有命中文档 —— 后端内部批数，不暴露给前端。
4. **最细粒度计数**：按 `HOSTIP` + `秒级 LOG_TIME` + `SOURCE_REQ` 分组计数 → 出 `cells[]`（按 `time` 升序）；**公共层到此为止，不做上卷**。

> 比对方式（`term` / `terms` / `range` / `exists`）由公共层按字段类型落地。

**下游怎么消费**（两接口唯一的差异）

| 调用方 | 传入 `rcvOnly` | 拿到的 `cells[]` | 自己的上卷 |
|---|---|---|---|
| 功能4 接口 A | **固定 `true`** | 只有有效来源（无 REPLY / 空来源） | 按 `秒 + sourceReq` 上卷（`ipaddress` 累加掉）→ `countBySource[]` + 合计 `ALL`（04 §5.1） |
| 功能5 接口 A（本页） | **透传前端入参** | `true` 同上；`false` 含 REPLY 空来源行 | 按 `ipaddress + 秒` 上卷（`sourceReq` 累加掉）→ `hosts[].points[]`（§5.1） |

---

### 5.1 接口 A · `txn_loading_balance/chart`

**URL / 方法**：`POST /api/v1/txn_loading_balance/chart`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：点 `Search`（3 项必选齐全、校验通过后一次性取全量）。

**入参**（`QueryMESTxnLoadingBalanceRo`，条件平铺顶层）

| 字段 | 类型 | 必填 | 比对字段（comm 索引） | 说明 |
|---|---|---|---|---|
| `environment` | string | 是 | `ENV`（term） | Environment（单选） |
| `startTime` / `endTime` | string | 是 | `LOG_TIME`（range 闭区间） | `yyyyMMddHHmmss`，前端传时带 `00`；跨度 ≤ 30 天 |
| `rcvOnly` | boolean | 否 | `COMM_R_TYPE` / `SOURCE_REQ`（见 §2.4） | **开（true）＝只算 XML/API2 外部请求；关（false）＝含 REPLY**。前端默认传 `true` |

```json
{
  "environment": "PIRUN",
  "startTime": "20260922154300",
  "endTime": "20261022154300",
  "rcvOnly": true
}
```

> **Chart Type / Scale 不进接口入参** —— 两者是纯前端展示控制（§2.3.1 / §2.3.2）：Chart Type 只切渲染、Scale 只对秒级出参做前端分桶，后端不感知、发一次请求即可切换。只有 `rcvOnly` 改变后端数据范围。

**出参**：全局响应包 `data` = `MESTxnLoadingBalanceDto`

| 出参字段 | 类型 | 来源 / 算法（comm 索引） | 说明 |
|---|---|---|---|
| `environment` | string | 入参回显 | 本次查询的环境 |
| `hosts[]` | object[] | 按 `HOSTIP` 分组 | 各 IP（AP）的时序，元素 `MESTxnLoadingBalanceHostDto` |

`hosts[]` 元素 `MESTxnLoadingBalanceHostDto`（一行 = 一个 IP）：

| 字段 | 类型 | 来源 / 算法（comm 索引） | 说明 |
|---|---|---|---|
| `ipaddress` | string | `HOSTIP` | IP（AP）地址 |
| `points[]` | object[] | 按 `秒级 LOG_TIME` 分组计数、`SOURCE_REQ` 已累加掉 | 该 IP 的秒级时序，元素 `{ time, count }`，按 time 升序 |

`points[]` 元素：`{ time, count }` —— `time` = 秒级时刻（`yyyyMMddHHmmss`，取 `LOG_TIME` 毫秒截断到秒），`count` = 该 IP 该秒的**请求数（comm 文档数，所有来源合计）**。

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": {
    "environment": "PIRUN",
    "hosts": [
      {
        "ipaddress": "10.18.100.1",
        "points": [
          { "time": "20260922154300", "count": 12 },
          { "time": "20260922154512", "count": 5 }
        ]
      },
      {
        "ipaddress": "10.18.100.2",
        "points": [
          { "time": "20260922154300", "count": 7 }
        ]
      }
    ]
  },
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**

1. **校验入参**：`startTime` / `endTime` 还原为时间、校验 `startTime ≤ endTime` 且跨度 ≤ 30 天（与公共层 §5.0.1 第 1 步同口径，接口层先挡一道）；不满足 ⇒ `ParameterInvalid`。
2. **调公共查询层**（§5.0.1）：以 `environment` / `startTime` / `endTime` / **`rcvOnly` 透传**调用，取回最细粒度 `cells[]`（前置校验、定索引、按批取数 + 分流过滤、最细计数都在公共层完成，本节不复述）。
3. **按 IP 上卷**：把 `cells[]` 按 `ipaddress` + `time`（秒）分组、对 `count` 求和（**`sourceReq` 这一维被累加掉**）→ 每个 IP 出 `points[{time, count}]`；**不再往上分桶**（分桶交前端）。
4. **组装出参**：`hosts[]` = 各 IP 的 `{ipaddress, points}`，**一次性单批返回**（不设游标）。

> 一行 comm 文档按其 `LOG_TIME` 计一次请求；`count` = 该 IP 该秒的文档数（所有来源合计）。`rcvOnly` 只在公共层影响取数范围（§5.0.1 第 3 步），不影响本页上卷方式——`rcvOnly = false` 时 REPLY 的空来源行也进 `cells[]`，照样计入 IP 的总数（正是开关「算全部」的意图）。
> 比对方式（`term` / `terms` / `range` / `exists`）由公共查询层按字段类型落地，本篇只列「入参 ↔ comm 索引字段」对应关系。
