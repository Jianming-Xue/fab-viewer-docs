# 功能 1 · COMM_R 定时解析

| 项 | 内容 |
|---|---|
| 模块 | 模块 4 · COMM_RCV 日志解析 |
| 使用者 | 后台定时任务（无页面入口） |
| 状态 | **定稿** |
| 版本 | v1.0.0 |

**入口**：定时任务，无 UI。

> 行文档的字段 / 取值口径以 `04-后台链路与数据模型.md` 为准；消息体解析的锚点方法借 `06-附录A-块首行解析方案.md` 的「等号定位法 / XML 标签取文本」，但**不搬那套全量解析**，本文只取指定的一两个值。索引字段类型以 `09-OpenSearch索引模板.md` 为准。

---

## 一、功能定位

| 项 | 内容 |
|---|---|
| 干什么 | 定时扫行索引里 `SERVER_CATEGORY = COMM_RCV` 且 `MSG_KIND = COMM_R` 的行，按 Callback 前缀分三类，各取一个值，写进**独立索引** `mes-log-comm-{yyyy.MM}` |
| 输入 | 行索引 `mes-log-line-*` 中 `SERVER_CATEGORY = COMM_RCV` + `MSG_KIND = COMM_R`（`::R::` 收到行）的文档 |
| 输出 | `mes-log-comm-{yyyy.MM}` 一篇一行、与源行 **1:1** |
| 不做什么 | 不做块、不做轨迹、不改行文档；`COMM_S` / `COMM_P` / 业务族一律不碰 |

---

## 二、分类（`COMM_R_TYPE`）

### 2.1 扫哪些行

```
索引：mes-log-line-*（读别名 mes-log-line-read）
过滤：system.name = MES-300Works
   且 SERVER_CATEGORY = COMM_RCV
   且 MSG_KIND = COMM_R
```

三条件同时满足才扫：`SERVER_CATEGORY = COMM_RCV` 把范围收窄到通信族收到方（值由文件名 `COMM_RCVsrv.1` 反推，`04` §3.2.1.3）；`MSG_KIND = COMM_R` 由加工层按 `dir_flag = ::R::` 已打好（`04` §3.2.3）。两者本文都直接消费、不重判。

### 2.2 三类判据

判据是本行 `LOG_BODY` 开头的 **Callback 前缀**，按**整段字面量**相等比较，第一个命中即停：

| 顺序 | `LOG_BODY` 开头字面量 | `COMM_R_TYPE` | 语义 |
|---|---|---|---|
| 1 | `RequestCallback:onCmMsg Received:` | `XML` | 外部系统请求（不带 Api2） |
| 2 | `Api2RequestCallback:onCmMsg Received:` | `API2` | 外部系统请求（带 Api2） |
| 3 | `ReplyCallback:onCmMsg Received:` | `REPLY` | 本系统发出后收到的回复 |

> 三类前缀互不重叠（`Request` / `Api2Request` / `Reply` 三个不同 token），相等比较不会串。`COMM_R` 不止这三类，本次只处理 **API2 / XML / REPLY**，其余族不落库（§六第 1 条）。REPLY 只识别 `ReplyCallback:` 前缀、不看消息体（消息体取值只对 API2 / XML，见 §三）。

### 2.3 三类处理表

| 族 | 是否解析 | 线索字段 | 落到 `SOURCE_REQ` 的值 |
|---|---|---|---|
| `XML` | 解析 | `<rvHeader><source><application>` 的标签文本（如 `H1.EAP`） | **原封保留**标签文本（`H1.EAP` → `H1.EAP`、`H2.EAP` → `H2.EAP`），同名系统跨站点天然分作两个值 |
| `API2` | 解析 | 请求头的 `msgTag` 值 | `POLLSRVdefault` → `POLL`，其余（含取不到）→ `IUI` |
| `REPLY` | **不解析** | — | 留空，只落 `COMM_R_TYPE` |

两类都**落到同一个字段 `SOURCE_REQ`（请求的系统来源）**：XML 为 `application` 标签**原文**（如 `H1.EAP` / `H2.EAP`）、API2 为 `POLL` / `IUI` 等，开放集合、按数据实际值动态生成；取值规则见 §3。REPLY 空。字段名不区分来源，族靠 `COMM_R_TYPE` 区分。

---

## 三、取字段口径

**`SOURCE_REQ` 语义**：表示**请求的系统来源**，开放集合、按数据实际值动态生成，作为展示层设计依据。两族取值方式不同：**XML 原封保留** `application` 标签文本（如 `H1.EAP` / `H2.EAP`），不截断、不加配置判据，见 §3.2；**API2** 取 `msgTag` 后按映射规则归类（`POLLSRVdefault` → `POLL`、其余 → `IUI`），见 §3.1。REPLY 族无请求来源、保持留空。

**共同前提**：所有取值都在本行 `LOG_BODY` 上做，不回源文件、不跨行。**两族（API2 / XML）取值起点相同**——都从 `... Received: DATA = ` **之后**的那段 Rule Message 作为输入串 `S`；`DATA = ` 前的 Callback 头只用于 §2.2 分类、不进取值。不套用 `06` 附录A 的 `FwEventManager:message to process: :>>L` 剥壳字面量（通信族的锚点是 `Received: DATA = `）。取不到一律留空，不截断、不打 MISS（同 `06` 附录A §六）。

### 3.1 API2 — `msgTag`

**完整真实样例**：

```text
2026/10/08 12:09:49.756	fab5mesuat-227566	::R::	Api2RequestCallback:onCmMsg Received: DATA = >>L FwSrvExecuteRuleTxn msgTag=POLLSRVdefault ruleName=RESETCONSTRAINTDAILYWAFERCOUNT attributes={ { class=ASSOC { class=A1 "PARAMETER" } { class=A1 "VALUE" } } { "TID" "fab5mesuat_227246_RESETCONSTRAINTDAILYWAFERCOUNT_20261008120949" } }
```

剥壳锚点：`Api2RequestCallback:onCmMsg Received: DATA = ` **之后**才是 Rule Message（`>>L FwSrvExecuteRuleTxn ...`）；**不要套用附录A 的 `FwEventManager:message to process: :>>L` 剥壳字面量**。本条里 `msgTag=POLLSRVdefault`，其后是 `ruleName` 与 `attributes`。

按**等号定位法**（`06` 附录A §2.1）从 `S` 里取 `msgTag`：

1. 在 `S` 里找 `msgTag=`（`=` **紧贴** key）。
2. Value = 从 `=` 之后到下一个「`=` 的 key 起点」为止，去首尾空白。
3. 剥首尾一对引号（若有）。

| 项 | 值 |
|---|---|
| 输入样例 1 | `msgTag=POLLSRVdefault ...` → 取到 `POLLSRVdefault` → `SOURCE_REQ = POLL` |
| 输入样例 2 | `msgTag=_INBOX.0A14232E.5C00D2590D367AF20D.1 ...` → 取到该值 → 不等于 `POLLSRVdefault` → `SOURCE_REQ = IUI` |

**取到 `msgTag` 后的映射**：

| 取到的 `msgTag` | `SOURCE_REQ` |
|---|---|
| 恰为 `POLLSRVdefault` | `POLL` |
| 其余任意值（含取不到） | `IUI` |

API2 族的 `SOURCE_REQ` 恒非空；§6 第 2/3 条据此处理。

### 3.2 XML — `application`

`S`（＝`Received: DATA = ` 之后那段，同 §三共同前提）是一段 XML（`<msg>…</msg>`，可能嵌在 `attributes` 的 `XMLDATA` 里，也可能就是裸 XML）。只取一个标签：

```
XPath：/msg/rvHeader/source/application
取法：取该节点的文本内容（text），不是属性
落库：文本原封保留（如 H1.EAP → H1.EAP），不截断点号、不加配置判据
```

| 项 | 值 |
|---|---|
| 输入样例 | `<msg><rvHeader><source><application>H1.EAP</application><msgBus>TibRv</msgBus><domain>H1</domain><address>H1.PRD.EAP.EDKB101</address></source><destination><application>H1.MES</application>…</destination></rvHeader><msgHeader>…</msgHeader><msgBody>…</msgBody></msg>` |
| 落 `SOURCE_REQ` | `H1.EAP` → **原封保留** `H1.EAP`（不截断点号）；`H2.EAP` → `H2.EAP`——两者即两个不同系统来源 |

**两个必须避开的坑**：

1. **取 `source` 下的，不取 `destination` 下的**。样例里两个 `application` 值不同（`H1.EAP` vs `H1.MES`），XPath 写死 `rvHeader/source/application`，不能只按标签名全局找第一个。
2. **在 `rvHeader` 下，不在 `msgHeader` 下**。`msgHeader` 下是 `srvMethod` / `txId` / `timeStamp` 等，没有 `application`。

> 若 XML 嵌在 `XMLDATA` 里，先用 `06` 附录A §一/§二的办法切出 `K=XMLDATA` 的 value 再交 XML 解析器；若是裸 XML 直接解析。**两条路最终都落到同一个 XPath**，下游不分叉。

### 3.3 REPLY — 不解析

只打 `COMM_R_TYPE = REPLY`，`SOURCE_REQ` 留空。它是本系统发出请求后收到的回执，不是新的外部请求，没有取字段意义。

---

## 四、输出索引 `mes-log-comm-{yyyy.MM}`

### 4.1 命名与约定

| 项 | 内容 |
|---|---|
| 索引名 | `mes-log-comm-{yyyy.MM}`，每月一个 |
| 模板名 | `mes-log-comm` |
| 读别名 | `mes-log-comm-read`（写在模板里，查询侧只认别名） |
| 写别名 | 不设，写入直接指定当月索引名 |
| 环境区分 | 索引名不带环境段，环境由框架 `prefix` 前置区分（同 `09`） |
| `dynamic` | `strict` |
| ISM | **共用 `mes-log-exec-keep`**：在该策略的 `ism_template` 加一条 `mes-log-comm-*` 模式（`priority` 100），其余不动——hot 0~360d、360d 起只读不删；**不新建策略**（同 `09` §二结果索引共用做法） |

### 4.2 字段表

| 字段 | 类型 | 来源 | 说明 |
|---|---|---|---|
| `LINE_ID` | keyword | 源行 `_id` | 关联回行文档；**同时作本文 `_id`**（见 4.3） |
| `LOG_TIME` | date | 源行 `LOG_TIME` | 该行的日志时刻 |
| `ENV` | keyword | 源行 `ENV` | `PROD` / `PIRUN` |
| `HOSTIP` | keyword | 源行 `HOSTIP` | 主机 IP |
| `SERVER_ID` | keyword | 源行 `SERVER_ID` | `COMM_RCVsrv.1`（身份来自文件名） |
| `SERVER_CATEGORY` | keyword | 源行 | `COMM_RCV` |
| `SERVER_NUMBER` | keyword | 源行 | `1` |
| `COMM_R_TYPE` | keyword | §二判定 | `XML` / `API2` / `REPLY`（封闭三值） |
| `SOURCE_REQ` | keyword | §3（取值见 §3.1 / §3.2） | **请求的系统来源**。XML：原封保留 `application` 标签文本（如 `H1.EAP` / `H2.EAP`，不截断、不配判据，见 §3.2）；API2：`POLLSRVdefault` → `POLL`、其余 → `IUI`（见 §3.1）；REPLY 留空。开放集合、按数据实际值动态生成，作展示层筛选依据 |

**不落 `LOG_RAW` / `LOG_BODY` 原文**：正文仍在行文档里，展示页要原文用 `LINE_ID` 回查行索引，避免在两处各存一份。

### 4.3 `_id` 与幂等

`_id = 源行的 `_id``——一条 `COMM_R` 行对应一篇 comm 文档，天然 1:1。重跑用 `index`（覆盖写）即可幂等：同一源行反复解析结果一致，不会产生重复文档。每轮重扫一段时间窗靠 `_id` 覆盖去重、跨轮不写重复，因此不设进度游标（同 `06` 的「跨轮接受重扫不加游标字段」）。

---

## 五、定时机制

**范式：固定时间窗重扫 + `_id` 覆盖幂等，不存游标**。同一行反复解析结果恒定，重扫安全且廉价；周期设计只求不漏行，不设追赶档和硬顶。

### 5.1 参数

| 项 | 值 |
|---|---|
| 触发周期 | **30 秒**，监控要快发现 |
| 右端（可见水位） | `now − 10s`，回退 10 秒等索引刷新（写成功 ≠ 马上可查，同告警 02） |
| 左端 | `now − 10s − 1分钟` |
| 窗口宽度 | **60 秒**左闭右开，周期 30 秒 ⇒ **轮轮重叠 30 秒**（重叠一半） |
| 回退量 / 窗口宽 | 10s / 60s，与索引刷新间隔一起调；调大只平移整条链，不改变窗口宽与重叠比 |

### 5.2 窗口怎么走

以 30 秒为一轮，右端永远卡在 `now − 10s`，左端永远比右端早 1 分钟：

```text
10:00:00 轮 → [09:59:50, 10:00:50)  ... 可见水位 10:00:50 = now-10s
10:00:30 轮 → [10:00:20, 10:01:20)
10:01:00 轮 → [10:00:50, 10:01:50)
```

每轮窗口宽 60 秒、相邻两轮起点差 30 秒 ⇒ 重叠 30 秒。**重叠段会被重扫，靠 `_id` 覆盖去重，不产生重复文档**——重叠即防漏的冗余。

### 5.3 每轮动作

| 步 | 动作 |
|---|---|
| 1 | **抢轮次锁**：`SELECT … WHERE Name='COMM_R' FOR UPDATE SKIP LOCKED`；返回 0 行 = 别人在跑，本轮直接结束（不排队、不补跑） |
| 2 | 登记归属：`UPDATE FvTurn SET Owner=:nodeId, StartedAt=:fireAt`（同一事务，失败随 `ROLLBACK` 回滚） |
| 3 | 算窗口：`right = now − 10s`，`left = right − 60s` |
| 4 | 查行索引：`system.name = MES-300Works` + `SERVER_CATEGORY = COMM_RCV` + `MSG_KIND = COMM_R` + `@timestamp ∈ [left, right)` |
| 5 | 逐行按 §二分类、§三取值 |
| 6 | 写 `mes-log-comm-{yyyy.MM}`（按 `LOG_TIME` 选月），`_id = LINE_ID`、**覆盖写** |
| 7 | `COMMIT`（放行锁）；**不写任何游标** |

**过滤 / 写入 / 幂等 / 进度 / 锁**：

| 项 | 内容 |
|---|---|
| 过滤 | `system.name = MES-300Works` + `SERVER_CATEGORY = COMM_RCV` + `MSG_KIND = COMM_R` + `@timestamp ∈ [left, right)` |
| 写入 | 按 `LOG_TIME` 选月索引，`_id = LINE_ID`、覆盖写 |
| 幂等 | 靠 `_id` 覆盖，重叠段重扫不重复 |
| 进度 | **不存游标**：窗口跟着 `now` 算、不依赖上一轮结果，无需持久化扫描进度 |
| 锁 | **必须加 `FvTurn` 行锁**：跨机互斥 + 同机防重入，见下 |

#### 5.3.1 `FvTurn` 轮次锁（只做互斥，不做游标）

本文**加轮次锁，但锁只用来互斥，不存、不推 `CursorTs`**——窗口跟着 `now` 算、轮轮重叠、靠 `_id` 覆盖，没有游标可推，**`CursorTs` 一列不用**。

| 项 | 口径 |
|---|---|
| 表名 | `FvTurn`（复用现成框架表，**不改表结构**） |
| 行定位 | `Name = 'COMM_R'`，与 `MONITOR` / `FAST` / `SLOW` 各占一行、各一把独立行锁，互不阻塞 |
| 用到的列 | `Name`（UK）、`Owner`（抢到本轮的节点，诊断用）、`StartedAt`（本轮触发时刻，诊断用）；**`CursorTs` 不用** |
| 预置 | `Name='COMM_R'` 一行由初始化脚本 / 运维预置；服务启动**不写、只校验存在且可读**，缺行直接启动失败（否则 `SKIP LOCKED` 返回 0 会伪装成「每次都被占用」、静默全停） |

```sql
-- ① 抢轮次：本轮第一条语句，跨机互斥
SELECT Name FROM FvTurn
 WHERE Name = 'COMM_R'
   FOR UPDATE SKIP LOCKED;      -- 必须带 SKIP LOCKED

-- ② 抢到后登记归属（同一事务，失败随 ROLLBACK 回滚）
UPDATE FvTurn SET Owner = :nodeId, StartedAt = :fireAt
 WHERE Name = 'COMM_R';

-- ③ 整轮扫描 + 写 OS 成功后 COMMIT 放行锁；不推 CursorTs
COMMIT;
```

**锁的边界**：

| 项 | 口径 |
|---|---|
| 事务范围 | 只包本轮扫描与写 OS；锁从 ① `SELECT` 持到 `COMMIT` |
| 抢不到 | 返回 0 行 = 别人在跑，**本轮整轮跳过**（事务直接结束）；不排队、不补跑——带 `SKIP LOCKED` 才不会锁释放后排队跑第二遍、造成周期漂移 |
| 同机防重入 | cron 固定速率触发，上一轮没完下次照样来 ⇒ 进程内「正在跑就跳过本次触发」标记（与跨机锁两层） |
| 一轮跑过 30 秒 | 持锁跨过下一个刻度，那个刻度被跳过；窗口跟着 `now` 算，下一轮照样覆盖那段时间 |
| 崩溃 | Oracle 行锁随事务回滚自动释放，下一轮别的节点直接接管，无主备切换 |
| 不引分布式锁 | 进程崩了事务回滚、行锁自动释放，不需要 Redis 租约与接管 |

### 5.4 窗口宽度的防漏机制

30 秒一轮、窗口 60 秒，靠两点保证不漏：
1. **右端回退 10 秒**覆盖「写入到可查」的索引刷新延迟；
2. **窗口宽 = 2 × 周期**，每轮把上一轮的后半段（30 秒）重扫一遍；某轮因抖动没扫到的行，下一轮窗口仍覆盖、重扫补上。

---

## 六、兜底与边界

| # | 情形 | 处理 |
|---|---|---|
| 1 | 三类前缀都不命中 | **不落库**（跳过该行，不写 comm 索引）。`COMM_R_TYPE` 只有三值、无兜底族；新族不会被识别，但本索引只服务这三类 |
| 2 | API2 无 `msgTag=`（取不到值） | `SOURCE_REQ = IUI`（同"其余兜底"，§3.1），`COMM_R_TYPE = API2` 不变 |
| 3 | `msgTag =` 中有空格（`=` 不紧贴 key） | 按附录A §六：该 `=` 取到空 key ⇒ 取不到 ⇒ `SOURCE_REQ = IUI`（同第 2 条） |
| 4 | XML 解析失败 / 找不到该 XPath | `SOURCE_REQ` 留空，`COMM_R_TYPE = XML` 不变 |
| 5 | XML 里 `application` 有多个 | 只取 `rvHeader/source` 下那个，其余忽略（§3.2 坑点 1） |
| 6 | 同一源行被重扫 | `_id` 覆盖，不产生重复文档 |

**兜底语义**：**API2 恒有来源**——取到 `POLLSRVdefault` 归 `POLL`、其余（含取不到）归 `IUI`，不出现空值（§3.1 / §6 第 2、3 条）。**XML 取不到 / 解析失败则留空**（§6 第 4 条），不截断、不打 MISS 标记（同 `06` 附录A §六）。REPLY 无来源、留空。
