# 功能 1 · COMM_R 定时解析

| 项 | 内容 |
|---|---|
| 模块 | 模块 4 · COMM_RCV 日志解析 |
| 使用者 | 后台定时任务（无页面入口） |
| 状态 | 草稿 |
| 版本 | v0.1.0 |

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

**为什么单独建索引**：行文档是「写一次不改」的事实底稿，解析结果是派生产物、会重跑；两者分库，解析逻辑改动不影响底稿，也方便给展示页一个窄而固定的查询面。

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

> **⚠️ 待更新（2026-12-13，用户口述）**：用户明确「Log Body 的判断没那么简单，稍后更新」。下面这张三类判据表是**临时版**，仅记了三个 Callback 前缀的字面量相等比较；真实判据更复杂（可能有更多变体 / 嵌套 / 前缀之外的条件），**等用户给完整规则后重写本节**，并连带复核 §2.3、§3、§6 兜底表。**在更新前不要按此表定稿或实现。**

判据是本行 `LOG_BODY` 开头的 **Callback 前缀**，按**整段字面量**相等比较，第一个命中即停：

| 顺序 | `LOG_BODY` 开头字面量 | `COMM_R_TYPE` | 语义 |
|---|---|---|---|
| 1 | `RequestCallback:onCmMsg Received:` | `XML` | 外部系统请求（不带 Api2） |
| 2 | `Api2RequestCallback:onCmMsg Received:` | `API2` | 外部系统请求（带 Api2） |
| 3 | `ReplyCallback:onCmMsg Received:` | `REPLY` | 本系统发出后收到的回复 |

> 三类前缀互不重叠（`Request` / `Api2Request` / `Reply` 三个不同 token），相等比较不会串。**只有这三类**：都不命中的 `COMM_R` 行**不落库**（见 §六第 1 条）。

### 2.3 三类处理表

| 族 | 是否解析 | 线索字段（§3 临时版，待重写） | 落到字段 |
|---|---|---|---|
| `XML` | 解析 | `<rvHeader><source><application>` 的标签文本（如 `H1.EAP`） | `SOURCE_REQ` |
| `API2` | 解析 | 请求头的 `msgTag` 值 | `SOURCE_REQ` |
| `REPLY` | **不解析** | — | `SOURCE_REQ` 留空，只落 `COMM_R_TYPE` |

两类都**落到同一个字段 `SOURCE_REQ`（请求的系统来源）**——线索字段是 msgTag / application，最终要映射成系统来源标识（`IUI` / `AMA` / `EAP` / `MCS` / `POLL` 等，开放集合），具体映射规则待后续给定（§3 ⚠️）；REPLY 空。字段名不区分来源，族靠 `COMM_R_TYPE` 区分。

---

## 三、取字段口径

> **⚠️ 待更新（2026-12-13，用户口述）**：用户明确「API2 和 XML 填什么值取决于后续的解析规则」。本节 §3.1（API2 取 `msgTag`）/ §3.2（XML 取 `rvHeader/source/application`）是**临时版**——落库字段名 `SOURCE_REQ` 已定，但**具体填什么值、按什么规则取，要等后续解析规则定了再重写本节**，连带复核 §4.2 字段说明、§6 兜底表、概览关键口径表。**在更新前不要按本节取值定稿或实现。**

**`SOURCE_REQ` 语义（已定）**：表示**请求的系统来源**，暂定候选 `IUI` / `AMA` / `EAP` / `MCS` / `POLL` 等（开放集合、会扩展；示例值来自业务方 2026-12-13 口述，作为展示层设计依据）。§3.1 的 `msgTag`、§3.2 的 `application`（如 `H1.EAP`）是**定位系统来源的线索字段**，不是最终落库值——最终落 `SOURCE_REQ` 的应是系统来源标识（如 `EAP`）。**如何从线索映射到系统来源标识，属后续解析规则，待给定后重写本节**；REPLY 族无请求来源、保持留空。

**共同前提**：所有取值都在本行 `LOG_BODY` 上做，不回源文件、不跨行。剥掉 `... ::R:: ` 前缀后的本体作为输入串 `S`。取不到一律留空，不截断、不打 MISS（同 `06` 附录A §六）。

### 3.1 API2 — `msgTag`

按**等号定位法**（`06` 附录A §2.1）从 `S` 里取 `msgTag`：

1. 在 `S` 里找 `msgTag=`（`=` **紧贴** key）。
2. Value = 从 `=` 之后到下一个「`=` 的 key 起点」为止，去首尾空白。
3. 剥首尾一对引号（若有）。

| 项 | 值 |
|---|---|
| 输入样例 | `msgTag=_INBOX.0A14232E.5C00D2590D367AF20D.1 ruleName=AMAJPJIJORULE attributes={ … }` |
| 取到（线索值） | `_INBOX.0A14232E.5C00D2590D367AF20D.1` → 待映射为系统来源标识再落 `SOURCE_REQ` |

**为什么用等号定位、不按空格全切**：`msgTag` 的值本身可能含点、不含空格，但同一请求头里 `ruleName="EAPReqJobInEx"` 这类值带引号、带空格——按空格全切会把后续结构切坏。等号定位只回退 key 起点，不切 value。

### 3.2 XML — `application`

`S` 是一段 XML（`<msg>…</msg>`，可能嵌在 `attributes` 的 `XMLDATA` 里，也可能就是裸 XML）。只取一个标签：

```
XPath：/msg/rvHeader/source/application
取法：取该节点的文本内容（text），不是属性
```

| 项 | 值 |
|---|---|
| 输入样例（业务方给料原文） | `<msg><rvHeader><source><application>H1.EAP</application><msgBus>TibRv</msgBus><domain>H1</domain><address>H1.PRD.EAP.EDKB101</address></source><destination><application>H1.MES</application>…</destination></rvHeader><msgHeader>…</msgHeader><msgBody>…</msgBody></msg>` |
| 取到（线索值） | `H1.EAP` → 待映射为系统来源标识（如 `EAP`）再落 `SOURCE_REQ` |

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
| 索引名（**已确认**） | `mes-log-comm-{yyyy.MM}`，每月一个 |
| 模板名 | `mes-log-comm` |
| 读别名 | `mes-log-comm-read`（写在模板里，查询侧只认别名） |
| 写别名 | 不设，写入直接指定当月索引名 |
| 环境区分 | 索引名不带环境段，环境由框架 `prefix` 前置区分（同 `09`） |
| `dynamic` | `strict` |
| ISM（**已确认**） | **共用 `mes-log-exec-keep`**：在该策略的 `ism_template` 加一条 `mes-log-comm-*` 模式（`priority` 100），其余不动——hot 0~360d、360d 起只读不删；**不新建策略**（同 `09` §二结果索引共用做法） |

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
| `SOURCE_REQ` | keyword | §3（线索见 §3.1 / §3.2） | **请求的系统来源**，候选 `IUI` / `AMA` / `EAP` / `MCS` / `POLL` 等（开放、可扩展），作展示层筛选依据。线索字段为 msgTag / application，具体映射待后续解析规则；REPLY 留空 |

**不落 `LOG_RAW` / `LOG_BODY` 原文**：正文仍在行文档里，展示页要原文用 `LINE_ID` 回查行索引，避免在两处各存一份。

### 4.3 `_id` 与幂等

`_id = 源行的 `_id``——一条 `COMM_R` 行对应一篇 comm 文档，天然 1:1。重跑用 `index`（覆盖写）即可幂等：同一源行反复解析结果一致，不会产生重复文档。

> 这条同时决定了「不需要进度游标」：每轮重扫一段时间窗，靠 `_id` 覆盖去重，跨轮重扫不写重复（同 `06` 的「跨轮接受重扫不加游标字段」）。

---

## 五、定时机制

**范式：A · 固定时间窗重扫 + `_id` 覆盖幂等，不存游标**（已拍板）。本文是纯投影——同一行反复解析结果恒定，重扫安全且廉价；周期设计只求「不漏行」，不必像告警服务那样为「扫重了有代价」设追赶档和硬顶。

### 5.1 参数（已定）

| 项 | 值 | 理由 |
|---|---|---|
| 触发周期 | **30 秒** | 本功能是**监控**，要快发现；比告警监控的 3 分钟短 |
| 右端（可见水位） | `now − 10s` | 写进行索引返回成功 ≠ 马上可查，回退 10 秒等索引刷新（同告警 02） |
| 左端 | `now − 10s − 1分钟` | 可见水位再往回 1 分钟 |
| 窗口宽度 | **60 秒**，左闭右开 | 周期 30 秒 ⇒ **轮轮重叠 30 秒**（重叠一半） |
| 回退量 / 窗口宽 | 10s / 60s | 与索引刷新间隔一起调；调大只是整条链往后平移，不改变窗口宽与重叠比 |

### 5.2 窗口怎么走

以 30 秒为一轮，右端永远卡在 `now − 10s`，左端永远比右端早 1 分钟：

```text
10:00:00 轮 → [09:59:50, 10:00:50)  ... 可见水位 10:00:50 = now-10s
10:00:30 轮 → [10:00:20, 10:01:20)
10:01:00 轮 → [10:00:50, 10:01:50)
```

每轮窗口宽 60 秒、相邻两轮起点差 30 秒 ⇒ 重叠 30 秒。**重叠段会被重扫，靠 `_id` 覆盖去重，不产生重复文档**——这正是选 A 的好处：不怕重扫，重叠就是防漏的冗余。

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

**过滤 / 写入 / 幂等 / 进度 / 锁**五条口径：

| 项 | 内容 |
|---|---|
| 过滤 | `system.name = MES-300Works` + `SERVER_CATEGORY = COMM_RCV` + `MSG_KIND = COMM_R` + `@timestamp ∈ [left, right)` |
| 写入 | 按 `LOG_TIME` 选月索引，`_id = LINE_ID`、覆盖写 |
| 幂等 | 靠 `_id` 覆盖，重叠段重扫不重复 |
| 进度 | **不存游标**：窗口跟着 `now` 算、不依赖上一轮结果，无需持久化扫描进度 |
| 锁 | **必须加 `FvTurn` 行锁**（已确认）：跨机互斥 + 同机防重入，见下 |

#### 5.3.1 `FvTurn` 轮次锁（只做互斥，不做游标）

**关键区分**：本文**加轮次锁，但锁只用来互斥，不存、不推 `CursorTs`**。告警 02 / 派生 06 的 `FvTurn` 行是「锁 + 游标」合一——它们追「扫到哪了」这种跨轮状态；本文窗口跟着 `now` 算、轮轮重叠、靠 `_id` 覆盖，没有游标可推。**所以 `CursorTs` 一列本文完全不用**，别照抄那两篇的推游标 SQL。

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
| 一轮跑过 30 秒 | 持锁跨过下一个刻度，那个刻度被跳过；**无需收敛**——窗口跟着 `now` 算，下一轮照样覆盖那段时间 |
| 崩溃 | Oracle 行锁随事务回滚自动释放，下一轮别的节点直接接管，无主备切换 |
| 不引分布式锁 | 进程崩了事务回滚、行锁自动释放，不需要 Redis 租约与接管 |

**为什么加了锁却没有硬顶**：告警 02 设 18 分钟追赶硬顶，是因为它游标链不重扫、积压必须限量；本文轮轮重叠、`_id` 覆盖，单轮跑过 30 秒只是跳过一个刻度，**不产生积压**，所以不需要追赶档和硬顶。

### 5.4 为什么窗口只留 1 分钟

监控求快，30 秒一轮、窗口 60 秒，靠两点保证不漏：
1. **右端回退 10 秒**覆盖「写入到可查」的索引刷新延迟；
2. **窗口宽 = 2 × 周期**，每轮把上一轮的后半段（30 秒）重扫一遍。即使某一轮因短暂抖动没扫到某行，下一轮的窗口仍覆盖那一行，重扫补上——代价只是多查一次，幂等兜底。

> 与告警 02 的区别：那边是「下一轮起点＝上一轮终点」的游标链、不重扫，所以要设 18 分钟硬顶防积压；本文窗口跟着 `now` 走、轮轮重叠，**不需要硬顶**——单轮跑过 30 秒只是让下一轮触发被跳过，下一轮窗口照样覆盖那段时间。

---

## 六、兜底与边界

| # | 情形 | 处理 |
|---|---|---|
| 1 | 三类前缀都不命中 | **不落库**（跳过该行，不写 comm 索引）。`COMM_R_TYPE` 只有三值、无兜底族；新族不会被识别，但本索引只服务这三类 |
| 2 | API2 无 `msgTag=` | `SOURCE_REQ` 留空，`COMM_R_TYPE = API2` 不变 |
| 3 | `msgTag =` 中有空格（`=` 不紧贴 key） | 按附录A §六：该 `=` 取到空 key ⇒ 取不到，`SOURCE_REQ` 留空 |
| 4 | XML 解析失败 / 找不到该 XPath | `SOURCE_REQ` 留空，`COMM_R_TYPE = XML` 不变 |
| 5 | XML 里 `application` 有多个 | 只取 `rvHeader/source` 下那个，其余忽略（§3.2 坑点 1） |
| 6 | 同一源行被重扫 | `_id` 覆盖，不产生重复文档 |

**统一语义**：取不到就留空，不截断、不打 MISS 标记——缺失是常态，截断会产出「半真半假」的值，比空值更难查（同 `06` 附录A §六）。

---

## 七、待确认点

1. **§2.2 Log Body 三类判据**：临时版，待用户给完整规则后重写（见 §2.2 顶部 ⚠️）。
2. **§3 取值口径**：API2 / XML 填什么值取决于后续解析规则，现为临时版，待规则定了重写（见 §3 顶部 ⚠️）。字段名 `SOURCE_REQ` 已定、不受影响。

> 其余口径（扫描周期 / 窗口、FvTurn 锁、ISM、`OTHER` 族）已于 2026-12-13 逐条拍板，从本节移除；结论见 §五、§5.3.1、§4.1、§2.2。
