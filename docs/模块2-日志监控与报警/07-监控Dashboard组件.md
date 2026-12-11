# 功能 7 · 监控 Dashboard

| 项 | 内容 |
|---|---|
| 模块 | 模块 2 · 日志监控与报警 |
| 组织方式 | **组件**，归属 `monitor-alarm` 模块 |
| 组件名 | **监控 Dashboard** |
| 挂载 | 通过**钩子挂到 Home 页面**，非独立菜单页（钩子细节由前端组件清单明确后回填） |
| 权限 | **无权限管控** —— 挂上即可见、可用 |
| 状态 | 已冻结（v1.0.0） |

**入口**：**`monitor-alarm` 模块 → 钩子挂载到 Home 页面** —— 非独立菜单，组件随 Home 页面出现；权限＝**无权限管控**，挂上即可见、可用（见 §1）。

> 字段与取值一律以 [`../04-后台链路与数据模型.md`](../04-后台链路与数据模型.md) 为准；本篇只记「展示什么、怎么取、何时刷」。

---

## 一、功能定位

**定位**：Home 页上的一个看板组件，**同一个界面展示两块独立信息**，仅供查看、两块**互不关联、不做对比**——

- **A 区（上）**：当前未 Resolved 的 Monitor-Alarm 报警数量
- **B 区（下）**：FAB / LIST 服务在各 Host IP 上的请求数量时序图

| 项 | 口径 |
|---|---|
| 布局 | **自上而下两块**：A 报警数量区在上、B FAB/LIST Loading 区在下 |
| 两区关系 | 独立展示，**不联动、不对比**；各自按自己的节奏刷新 |
| 刷新方式 | **前端主动定时发起**（轮询），两区节奏不同：A 每 30s、B 每 20s |
| 自动刷新开关 `Auto Refresh` | **一个全局开关同时控制 A、B 两区**的自动刷新：开启时两区各自轮询、关闭时两区**同时停止**；供用户停住画面查看（关闭后 B 区可缩放，见 §3.4） |
| 组件名 | **监控 Dashboard**（英文标识由前端组件清单回填） |
| 挂载 | 通过钩子挂到 Home 页面，非独立菜单页 |
| 权限 | 无权限管控 |

---

## 二、A 区 · 报警数量

### 2.1 展示内容

进页面即直观展示 **Monitor-Alarm 产生的、尚未 Resolved 的报警条数**，按 System Misc 配置的**等级**分类，分别统计每个等级的报警条数。

| 项 | 口径 |
|---|---|
| 统计对象 | 未 Resolved（`ResolvedTime IS NULL`）的报警 |
| 等级来源 | System Misc 配置 `system.global.priority`（`P1`~`P4`）；**动态**——配几个等级就出几列 / 几个数 |
| 等级排序 | **按等级名字符排序**展示（非人工固定顺序） |
| 顶部数字 | 每个等级一个数量；**某等级没有报警 → 补 0** |
| 顶部汇总 | 顶部各等级数量 = 下方详情表格对应等级列的**合计**；由**前端自行汇总**（配置不变时成立） |

### 2.2 详情表格（Alarm Detail 开关）

A 区带一个 **`Alarm Detail` 开关**，打开后展开报警数量详情表格；关闭则收起。**默认关闭**。

| 项 | 口径 |
|---|---|
| 开关名 | `Alarm Detail` |
| 默认 | **关闭**（表格默认收起，用户打开开关才展开） |
| 列 | `Environment` + `Function` + **每个等级一列**（列头＝等级名，单元格只填该等级的数量） |
| 行粒度 | `Environment × Function` 一行 |
| 行过滤 | 该行**至少一个等级数量 > 0 才返回**；所有等级都 ≤ 0 的行**不返回** |
| `Environment` | 取报警里**实际出现的环境**（不是环境全集） |
| `Function` | 见 §2.3 |

### 2.3 Function 取值（3 种）

表格 `Function` 列目前只有 3 种取值；**`Rule Recovered` 不展示**。

| Function（展示名） | 来源状态表 | 过滤 |
|---|---|---|
| `MES Keyword Monitor` | `FvLogMonitorAlarmState` | `ResolvedTime IS NULL` |
| `Server Hang Monitor` | `FvSrvHangMonitorAlarmState` | `IssueType='Server Hang'` 且 `ResolvedTime IS NULL` |
| `Endless Rule Monitor` | `FvSrvHangMonitorAlarmState` | `IssueType='Endless Rule'` 且 `ResolvedTime IS NULL` |

> 三类报警的状态都从**状态表**取（关键字一张表、Server Hang 与 Endless Rule 共一张表靠 `IssueType` 区分），**不读 OS、不 join 规则表**；具体表名与过滤条件见上表。

### 2.4 取数节奏

| 项 | 口径 |
|---|---|
| 首次 | **进页面抓第一次** |
| 之后 | 每 **30s** 抓一次 |
| 发起方 | **前端主动**发起（轮询） |
| 自动刷新开关 | 受全局开关 **`Auto Refresh`** 控制（§1）：关闭后 A 区停止 30s 轮询，与 B 区**同时停** |
| 接口 | A 区全部数据走**一个接口**（§4.1）；顶部数量由前端对该接口返回汇总 |

---

## 三、B 区 · FAB / LIST Loading

### 3.1 展示结构

| 项 | 口径 |
|---|---|
| 卡片 | **每个服务类别一个卡片** —— FAB 一个、LIST 一个，分开两个卡片 |
| 卡片内分图 | 卡片内部**按环境分坐标图表**（一个环境一张图） |
| 图标题 | **环境名 + 服务类名 + Server Loading**，如 `PROD FAB Server Loading` |
| 图类型 | **折线图** |
| 折线 | **每个 Host IP 一条折线**，画在该环境的坐标图上 |
| 横轴 | 时间，**恒定保持 30 分钟窗口** |
| 纵轴 | 请求数量 |

### 3.2 数据口径

| 项 | 口径 |
|---|---|
| 数据源 | **块文档**（块索引 `ENV` / `SERVER_CATEGORY` / `HOSTIP` / `START_TIME`） |
| 请求数定义 | 一个块按 `START_TIME` 计**一次请求**，某 IP 某时刻的数量＝该时刻命中的块文档数 |
| Server Category | 只取 `FAB` / `LIST` 两类（`SERVER_CATEGORY` 等值） |
| Host IP | 由**接口输出**（`HOSTIP`），不前端写死 |

### 3.3 环境基准与关注环境

进页面要读**两个**环境相关的东西，作用不同：

| # | 项 | 来源 | 作用 |
|---|---|---|---|
| 1 | 环境列表 | 进页调接口查**一次**（复用 `sys_misc/env/list`） | 作为数据展示的**基准**——有几个环境就出几张图 |
| 2 | 关注环境配置 | 进页从 **System Misc** 读一个**字符串配置** | 决定**展示哪些环境** |

**关注环境配置规则**：

- 该配置是一个字符串，取值是**环境列表里的某一个**。
- **没配 → 关注全部环境**（环境列表里的都展示）。
- **配了 → 只展示这一个环境**的数据。
- 实现上：**接口返回全部环境的数据，前端按关注配置过滤**。

### 3.4 取数与轮询

| 项 | 口径 |
|---|---|
| 首次查询 | End Time ＝ **当前时刻**，Start Time ＝ **当前时刻 − 30 分钟**；两者**取值到秒**（`yyyyMMddHHmmss`） |
| 之后 | 每 **20s** 轮询一次**增量** |
| 增量合并 | 前端把增量**追加**到现有序列；窗口保持 30 分钟，**滑出最老的点** |
| 自动刷新开关 | 受全局开关 **`Auto Refresh`** 控制（§1），与 A 区**同一个开关**：关闭后 B 区停止 20s 轮询并定格，便于查看 / 缩放 |
| 横轴缩放 | **停止轮询后**可缩放：**框选放大 + 粒度自适应 + 横向滚动 + 逐级回退 / 一键重置**；**只缩放已加载的 30 分钟数据，不接历史** |

> 横轴恒定 30 分钟：轮询开启时末端跟着当前时刻滚动、早期点滑出；轮询停止后定格，用户对定格的 30 分钟数据做缩放。

---

## 四、接口

### 4.0 接口总表与全局约定

**服务归属**：本章 2 条接口全部在 **`telemetry-hub`** 服务下。下表路径是**服务内注册路径**（均以 `/api` 开头）；**前端调用时一律在前面加 `/telemetry-hub` 前缀**，如 `/telemetry-hub/api/v1/dashboard/alarm_count`，网关转发时去掉。

| # | 服务内路径 | 方法 | 用途 | 调用时机 |
|---|---|---|---|---|
| 1 | `/api/v1/dashboard/alarm_count` | `POST` | 未 Resolved 报警按 `Environment × Function × 等级` 计数 | 进页首次 + 每 30s |
| 2 | `/api/v1/dashboard/server_loading` | `POST` | 按环境 + Server Category 返回各 IP 的请求数时序 | 进页首次 + 每 20s 增量 |

**各调用点用到的接口**（含复用的旧接口，URL 均为**前端实际调用路径**，带 `/telemetry-hub` 前缀）：

| 调用点 | 用到的接口 | 用途 |
|---|---|---|
| 进页面（A 区） | `GET /telemetry-hub/api/v1/sys_misc/priority/list` | 取等级候选 → 按字符排序生成等级列（§2.1） |
| 进页面（A 区） | `POST /telemetry-hub/api/v1/dashboard/alarm_count` | 首抓未 Resolved 报警计数 |
| 进页面（B 区） | `GET /telemetry-hub/api/v1/sys_misc/env/list` | 取环境列表 → 作展示基准 |
| 进页面（B 区） | `GET /telemetry-hub/api/v1/sys_misc/list?category=dashboard` | 取「关注环境」配置（§4.3，通用接口按 `item` 过滤） |
| 进页面（B 区） | `POST /telemetry-hub/api/v1/dashboard/server_loading` | 首查 30 分钟时序 |
| 每 30s（A 区） | `POST /telemetry-hub/api/v1/dashboard/alarm_count` | 轮询报警计数 |
| 每 20s（B 区） | `POST /telemetry-hub/api/v1/dashboard/server_loading` | 轮询增量时序 |

> `priority/list` / `env/list` / `sys_misc/list` 均为**既有接口**，本篇只消费、不新增接口；关注环境配置复用通用查询接口 `sys_misc/list`（消费口径见 §4.3）。三者均属 `telemetry-hub` 下 System Misc，异常时对应区块空、不阻断其他部分。

**全局约定**（引用既有后端设计，本篇不另立）

| 项 | 约定 | 来源 |
|---|---|---|
| 时间格式 | `startTime` / `endTime` 一律 `yyyyMMddHHmmss`（14 位） | 本篇 |
| 响应外壳 | 1 / 2 两条 REST 统一走全局响应包 `code` / `success` / `errMsg` / `data` / `txId`，业务数据一律放 `data`；成功 `code = OK`、`success` 输出 `0` / `1`；业务类失败 HTTP 恒 200 | 模块6 |
| 对象命名 | 入参 `Ro`、出参 `Dto` | 模块6 |
| 权限 | 无权限管控，组件挂载即可调用 | 本篇 §1 |

> 以下 URL / 方法 / Ro / Dto 命名与字段类型是前端按界面规格给出的「建议设计」，供后端参考。

### 4.1 接口 1 · `alarm_count`（报警数量）

**URL / 方法**：`POST /api/v1/dashboard/alarm_count`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：进页首次 + 每 30s 轮询。

**入参**（`QueryDashboardAlarmCountRo`）：本接口无业务查询条件，条件固定为「全部未 Resolved 报警」，故入参可空；如后续要按环境收窄再加字段。

```json
{}
```

**出参**：全局响应包 `data` = **`DashboardAlarmCountDto[]`**（直接数组，无外层包装）

`data` 元素 `DashboardAlarmCountDto`：

| 字段 | 类型 | 说明 |
|---|---|---|
| `environment` | string | 报警里实际出现的环境 |
| `function` | string | 三选一：`MES Keyword Monitor` / `Server Hang Monitor` / `Endless Rule Monitor` |
| `counts[]` | object[] | 该行各等级的数量，元素 `{ priority, count }`；只回数量 > 0 的等级（行过滤见 §2.2） |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": [
    {
      "environment": "PROD",
      "function": "MES Keyword Monitor",
      "counts": [
        { "priority": "P1", "count": 2 },
        { "priority": "P3", "count": 1 }
      ]
    },
    {
      "environment": "PIRUN",
      "function": "Server Hang Monitor",
      "counts": [
        { "priority": "P2", "count": 1 }
      ]
    },
    {
      "environment": "PROD",
      "function": "Endless Rule Monitor",
      "counts": [
        { "priority": "P4", "count": 3 }
      ]
    }
  ],
  "txId": "3f9c1b7e2a4d"
}
```

> 等级列不由本接口给出 —— 前端进页从 `priority/list` 取全部等级候选、按字符排序生成列（§2.1）。本接口 `counts[]` 里没出现的等级，前端按该口径补 0。

**逻辑（By Step，后端）**

1. 查两张状态表：`FvLogMonitorAlarmState`（全量）、`FvSrvHangMonitorAlarmState`（`IssueType IN ('Server Hang','Endless Rule')`）。
2. 只取 `ResolvedTime IS NULL` 的行；`Rule Recovered`（`IssueType='Rule Recovered'`）不取。
3. 按 `Environment + Function + Priority` 分组计数；`Function` 由来源表 / `IssueType` 映射成 §2.3 的三个展示名。
4. 丢弃该 `Environment + Function` 下所有等级数量都 ≤ 0 的组（空组不返回）。
5. 组装 `data[]`：`data` 元素为 `DashboardAlarmCountDto`，每个元素 `counts[]` 只放数量 > 0 的等级（等级名原样取自状态表 `Priority`，字符排序与补 0 由前端按 `priority/list` 口径处理）。

> 顶部各等级数量**由前端对 `data[].counts[]` 汇总**得到，缺失等级补 0；后端不做顶部汇总。

### 4.2 接口 2 · `server_loading`（FAB / LIST 请求数时序）

**URL / 方法**：`POST /api/v1/dashboard/server_loading`（服务内路径；前端调用加 `/telemetry-hub` 前缀）

**调用时机**：进页首次（全量 30 分钟）+ 每 20s 增量。

**入参**（`QueryDashboardServerLoadingRo`）

| 字段 | 类型 | 必填 | 比对字段（块索引） | 说明 |
|---|---|---|---|---|
| `startTime` / `endTime` | string | 是 | `START_TIME`（range 闭区间） | 首查＝当前时刻 − 30min ~ 当前时刻；增量查＝上次末点之后 ~ 当前时刻 |

> **只传时间** —— `Server Category` 限定死 `FAB` / `LIST`（后端固定按这两类过滤，不进入参）；环境同样不进入参、由前端按「关注环境配置」过滤（§3.3）。

```json
{
  "startTime": "20261211140000",
  "endTime": "20261211143000"
}
```

> **环境不进入参** —— 接口返回**全部环境**的数据，前端按「关注环境配置」过滤（§3.3）。

**出参**：全局响应包 `data` = **`DashboardServerLoadingDto[]`**（数组，无 Map 包装）。每个元素 = 一个「环境 + Server Category」分组，`environment` / `serverCategory` / `hosts[]` 三者**同级**。

`data` 元素 `DashboardServerLoadingDto`：

| 字段 | 类型 | OS 索引字段 | 说明 |
|---|---|---|---|
| `environment` | string | `ENV` | 环境 |
| `serverCategory` | string | `SERVER_CATEGORY` | `FAB` / `LIST` |
| `hosts[]` | object[] | — | 该组下的时序点数组，元素 `{ time, counts }`（见下） |

`hosts[]` 元素 —— **key 为 `time`，value 为「IP → 数量」的 KV 数组**：

| 字段 | 类型 | OS 索引字段 | 说明 |
|---|---|---|---|
| `time` | string | `START_TIME` | 时刻（秒级），作该元素的 key |
| `counts` | object[] | — | 数组，每个元素是一个单 KV 对象 `{ "<ipaddress>": count }`：key 为 Host IP（`HOSTIP`），value 为该 IP 该时刻的块文档数（请求数） |

```json
{
  "code": "OK",
  "success": 1,
  "errMsg": "",
  "data": [
    {
      "environment": "PROD",
      "serverCategory": "FAB",
      "hosts": [
        { "time": "20261211142500", "counts": [ { "10.18.100.1": 12 }, { "10.18.100.2": 7 } ] },
        { "time": "20261211142520", "counts": [ { "10.18.100.1": 9 } ] }
      ]
    },
    {
      "environment": "PIRUN",
      "serverCategory": "FAB",
      "hosts": [
        { "time": "20261211142500", "counts": [ { "10.18.200.1": 5 } ] }
      ]
    }
  ],
  "txId": "3f9c1b7e2a4d"
}
```

**逻辑（By Step，后端）**

1. 定块索引：取入参时间两端生成块索引名（按 `START_TIME` 定日 / 月），跨期展开。
2. 在块索引上按 `SERVER_CATEGORY`（`terms`＝**固定 FAB/LIST**，不进入参）过滤、`START_TIME` 闭区间打点；**不按环境过滤**（环境由前端筛）。
3. 按 `ENV + SERVER_CATEGORY + START_TIME`（秒）+ `HOSTIP` 分组计数。
4. 组装 `data[]`：按 `environment + serverCategory` 分组，每组出一个 `DashboardServerLoadingDto`（`environment` / `serverCategory` / `hosts[]` 三者同级）；`hosts[]` 按时刻排列，每个元素 `time` 为该时刻、`counts` 为 `{ "<ip>": count }` 单 KV 对象组成的**数组**（同一时刻下各 IP 各占一个元素）。

> 增量请求靠 `startTime` 收窄到上次末点之后，后端逻辑与首查完全一致，不另设增量接口。

### 4.3 依赖的 System Misc 配置

本组件进页面读 **3 个 System Misc 配置**：2 个为**既有**（`mes.global.environments` / `system.global.priority`，本组件只消费）、1 个为**本次新增**（`mes.dashboard.focused.environment`，需在 `FvMisc` 初始化脚本 / 运维落库补行，页面不提供新增入口）。三个配置的契约与消费口径**全部在本节写全**，读取接口复用既有；本节只列本组件**需要的契约与消费口径**。

| # | 配置项 `Item` | `Category` | `ValueType` | 值 / 形态 | 读取接口 | 状态 |
|---|---|---|---|---|---|---|
| 1 | `mes.global.environments` | `global` | `Json` | `List<string>`，如 `["PROD","PIRUN"]` | `GET /api/v1/sys_misc/env/list` | 已有 |
| 2 | `system.global.priority` | `global` | `Json` | `List<string>`，如 `["P1","P2","P3","P4"]` | `GET /api/v1/sys_misc/priority/list` | 既有 |
| 3 | `mes.dashboard.focused.environment` | `dashboard` | `Text` | **空 / 某个环境名**（如 `PROD`） | `GET /api/v1/sys_misc/list?category=dashboard`（按 `item` 挑） | **本次新增**（复用既有接口读取） |

**① `mes.global.environments`（已有，本组件只消费）**

| 项 | 口径 |
|---|---|
| 默认形态 | `Json` · `List<string>`，如 `["PROD","PIRUN"]` |
| 读取 | `GET /api/v1/sys_misc/env/list` → `data` = `List<string>`（去重 + 排序） |
| 本组件用途 | B 区环境基准 —— 有几个环境就出几张图（§3.3）；不做改动 |

**② `system.global.priority`（既有，本组件只消费）**

| 项 | 口径 |
|---|---|
| `Item` | `system.global.priority` |
| `Category` | `global` |
| `ValueType` | `Json` |
| `Value` | `List<string>`，如 `["P1","P2","P3","P4"]`；空 ⇒ 回落 `DefaultValue` ⇒ 仍空出 `[]` |
| `DefaultValue` | 建议 `["P1","P2","P3","P4"]`（可空，与读取回落口径一致） |
| 读取 | `GET /api/v1/sys_misc/priority/list` → `data` = `List<string>`（去重 + **字符排序**） |
| 本组件用途 | A 区等级候选 + 详情表格等级列头（§2.1 按字符排序、动态出列）；与模块2 配置页等级下拉共用同一项 |
| 消费口径 | 等级列由此接口**全量**给出并按字符排序；接口 1 `counts[]` 里没出现的等级前端补 0（§4.1） |

**③ 新增配置项 `mes.dashboard.focused.environment` 契约**

| 项 | 口径 |
|---|---|
| `Item` | `mes.dashboard.focused.environment` |
| `Category` | `dashboard` |
| `ValueType` | `Text` |
| `Value` | **可空**：空 ＝ 关注全部环境；非空 ＝ 单个环境名，取值必须是 `mes.global.environments` 里的某一个 |
| `DefaultValue` | 空（＝默认关注全部环境） |
| 校验 | 非空时须在环境候选内；不在候选内按「空」处理（＝关注全部），不报错阻断 |
| 消费 | 前端进页读一次 → 空则展示全部环境、非空则只展示该环境的图（§3.3） |

**④ 读取口径（复用既有通用接口，不新增接口）**

不新增专用读取接口。前端复用既有通用查询接口 `GET /api/v1/sys_misc/list?category=dashboard`（`data` = `SystemMiscDto[]`），从返回数组里按 `item == 'mes.dashboard.focused.environment'` 挑出该条，取 `value`（`Text` 型 ⇒ 字符串）。

| 项 | 口径 |
|---|---|
| 请求 | `GET /telemetry-hub/api/v1/sys_misc/list?category=dashboard`（`category` 等值过滤，只回该分类配置） |
| 取数 | `data` 数组中按 `item` 精确匹配本配置项，取该条 `value`（字符串）；匹配不到 ⇒ 按「空」处理 |
| 空值回落 | `value` 空 ⇒ 回落同条 `defaultValue`（本配置建议空），仍空 ⇒ 视为「关注全部环境」；合法性（是否在 `mes.global.environments` 内）由前端按上表兜底，不报错阻断 |
| 异常 | 接口异常 / 读不到配置 ⇒ 前端按「关注全部环境」处理，不阻断 B 区 |

> 为什么复用 `sys_misc/list` 而不单造接口：该配置是**单值**，通用 `list` 返回的 `SystemMiscDto` 已含 `item` / `value` / `valueType` / `defaultValue`，前端按 `item` 取 `value` 即可，无需为单个标量配一个专用接口。配置项本身（`mes.dashboard.focused.environment`）仍需按 §1 落库新增。
