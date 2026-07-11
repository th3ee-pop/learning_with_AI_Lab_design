# AI辅助学习实验研究平台系统设计方案

> 状态：已确认
> 最后更新：2026-07-11
> 权威性：当前产品架构依据
> 替代关系：无

版本：v0.4（工程试点架构已确认） · 日期：2026-07-11

---

## 一、项目定位与设计原则

本平台是面向教育技术学研究的**实验操作系统**，核心价值不是教学功能本身，而是：

1. **实验条件的精确控制**：研究者无需编程即可配置实验设计（单因素/多因素/混合）、分组与AI支持条件；
2. **全过程数据采集**：从被试进入到退出，所有行为落入一条统一时间戳的事件流，直接服务于量化分析、行为序列分析（LSA）、认知网络分析（ENA）与质性编码；
3. **数据可靠性优先**：断网、刷新、切屏都不应造成数据丢失或时间戳失真。

设计原则（基于"云部署 + 30–100并发 + AI辅助单人开发"的约束）：

- **单一代码库、最少运维**：优先托管服务（BaaS），避免自己维护消息队列、多服务集群；
- **一切皆事件**：所有模块的行为记录统一写入同一张事件表，分析口径一次定义、处处复用；
- **配置驱动**：实验流程、AI条件、任务参数都是数据库里的JSON配置，而非硬编码，新实验不改代码。

---

## 二、总体架构与技术选型

### 2.1 推荐技术栈

| 层 | 选型 | 理由 |
|---|---|---|
| 前端 + 后端 | **Next.js（React + TypeScript）** | 单一代码库同时承载被试端、研究者端与API；AI编码工具（Claude Code等）对该栈支持最成熟 |
| 数据库/认证/存储/实时 | **Supabase（托管PostgreSQL）** | 免运维；自带行级权限、文件存储（录音/截图/PDF素材）、Realtime通道（为三期协作学习预留）；国内访问可自部署或换用同类方案 |
| AI接入 | Next.js API Route 做**服务端代理** | API Key 不落前端；在代理层统一实施AI条件策略（限次、系统提示词注入、延迟）并落库记录 |
| UI组件 | Tailwind CSS + shadcn/ui | 快速产出整洁的研究工具界面 |
| 部署 | 前端/服务端部署于腾讯云；数据库用 **Supabase 官方云**（付费订阅保障容量与性能），在腾讯云上加反向代理加速访问 | 30–100并发下单机2C4G即绰绰有余；⚠️ 见6.5节关于跨境数据与延迟的风险提示 |

> 备选：若团队更熟悉Python，可用 FastAPI + Vue3 + PostgreSQL 等价实现，架构不变。

### 2.2 架构总览

```
┌─────────────────────────────────────────────────────┐
│  被试端 (Web)                     研究者端 (Web)      │
│  ├─ 登录(编号+项目+组别)           ├─ 实验创建/配置     │
│  ├─ 实验流程执行器                 ├─ 流程编排          │
│  ├─ 任务容器(阅读/视频/写作/…)      ├─ 实时监控面板      │
│  ├─ AI对话面板                    ├─ 数据查询/导出     │
│  └─ 行为采集SDK(埋点+本地缓冲)      └─ AI条件策略配置    │
└──────────────┬──────────────────────┬───────────────┘
               │ HTTPS                │
┌──────────────▼──────────────────────▼───────────────┐
│  Next.js 服务端                                       │
│  ├─ /api/events/batch   事件批量上报(含服务器时间校正)  │
│  ├─ /api/ai/chat        AI代理(策略执行+完整记录)      │
│  ├─ /api/export         CSV/XLSX导出生成              │
│  └─ /api/admin/*        实验管理接口                   │
└──────────────┬───────────────────────────────────────┘
┌──────────────▼───────────────────────────────────────┐
│  Supabase / PostgreSQL                                │
│  ├─ 业务表(实验/条件/被试/会话/任务)                    │
│  ├─ events 统一事件流表(核心)                          │
│  ├─ ai_messages AI对话内容表                          │
│  ├─ artifacts 学习成果表(作文/答案/笔记快照)            │
│  └─ Storage(音频/素材/PDF/视频)                        │
└───────────────────────────────────────────────────────┘
```

---

## 三、核心数据模型

### 3.1 业务表

```sql
research_groups            -- 课题组租户
  id, name, created_at

research_group_members     -- 研究者的课题组角色
  research_group_id, user_id, role(owner/researcher)

participants               -- 全局稳定、匿名的参与者；不存任何真实身份字段
  id, status, created_at

experiments                -- 实验容器，归属于一个课题组
  id, research_group_id, exp_num, name, design_type, status(draft/published/closed)

experiment_versions        -- 发布后不可变的实验快照
  id, experiment_id, version_no, flow_config, config_hash, published_at

provider_config_versions   -- 模型端点、模型名和默认参数的不可变快照；密钥单独加密管理
  id, provider_name, base_url, model_id, default_params

ai_policy_versions         -- 系统提示词与 AI 策略的不可变快照
  id, mode(none/free), provider_config_version_id, system_prompt, params, policy_hash

conditions                 -- 某实验版本内的条件
  id, experiment_version_id, condition_num, name, ai_policy_version_id

enrollments                -- 一个参与者纳入一个实验版本的实验内被试身份
  id, participant_id, experiment_version_id, condition_id, subject_code,
  enrollment_token_hash, allocation_method, allocation_seed, assigned_at, status

sessions                   -- 一次浏览器会话；可从同一 enrollment 恢复
  id, enrollment_id, current_step_key, status, login_at, last_heartbeat_at,
  finished_at, client_info
```

### 3.2 统一事件流表（系统地基）

所有行为——页面、鼠标、键盘、视频操作、阅读翻页、写作编辑、AI交互、任务提交——都写入这一张表：

```sql
events
  id, event_id(UUID, 客户端生成), session_id, enrollment_id,
  step_key, page_instance_id, seq,
  event_type(TEXT), event_schema_version, event_detail(JSONB),
  client_wall_ts, client_monotonic_ms,
  server_received_ts, clock_offset_ms, clock_rtt_ms
```

`UNIQUE(session_id, event_id)` 保证离线重传幂等。`server_received_ts` 是审计接收时间；校正后的客户端时间仅是估计分析时间，不能要求全会话单调。单页面的严格顺序由 `page_instance_id + seq` 确定。`event_type` 保持 TEXT，事件字典定义每个类型的 JSON 字段与 `event_schema_version`，不使用数据库 enum。

**事件字典（一级分类 · 可扩展）**：

| event_type | event_detail 示例 |
|---|---|
| session_start / session_end / heartbeat | client_info |
| page_view / page_leave / tab_blur / tab_focus | page_id, duration_ms |
| mouse_click | target_id, x, y |
| key_input | field_id, length_delta（只记节奏与增量，默认不记按键内容） |
| video_play / video_pause / video_seek / video_rate | progress_s, from_s, to_s, rate |
| read_page_enter / read_page_leave / read_scroll | page_no, dwell_ms, scroll_pct |
| write_edit | op(insert/delete/paste), pos, len, snapshot_id |
| ai_prompt / ai_response / ai_adopt | message_id, latency_ms, adopt_type(复制/引用/采纳) |
| task_submit / task_revise | artifact_id, attempt_no |
| note_create / note_voice | note_id, audio_url |

> 短代码（如原型中的 PL/PA/SB）在导出层做映射，库内保留可读的 event_type，避免歧义。

### 3.3 内容类表

```sql
ai_messages      -- AI对话全文（与events中的ai_prompt/ai_response通过message_id关联）
  id, session_id, task_id, role(user/assistant/system),
  content, model, tokens, latency_ms, turn_no, created_at

artifacts        -- 学习成果与过程快照
  id, session_id, task_id, kind(essay/answer/note/code),
  content, version_no, is_final, created_at

writing_snapshots -- 写作过程定时快照（每30–60秒），支持重放
  id, artifact_id, content, created_at
```

---

## 四、实验流程编排设计

采用**版本化的线性步骤 + 按条件分支**的表单式配置（不做拖拽画布，覆盖90%实验设计且开发量小一个数量级）。流程在发布时随 `experiment_version` 冻结，步骤用稳定 `step_key` 而不是数组下标关联事件与恢复状态：

```json
{
  "flow": [
    { "step_key": "consent", "type": "consent",   "title": "知情同意" },
    { "step_key": "pre_survey", "type": "survey", "survey_id": "pre_test", "time_limit_min": 10 },
    { "step_key": "video_task", "type": "task",   "task_type": "video",
      "config": { "video_url": "...", "allow_seek": true, "allow_rate": [1, 1.25, 1.5] },
      "time_limit_min": 20, "min_duration_min": 5 },
    { "step_key": "writing_task", "type": "task", "task_type": "writing",
      "config": { "prompt": "请写一篇…", "min_words": 300 } },
    { "step_key": "post_survey", "type": "survey", "survey_id": "post_test" },
    { "step_key": "end", "type": "end", "message": "实验结束，感谢参与" }
  ],
  "branch_overrides": {
    "condition_2": { "step_3.config.allow_seek": false }
  }
}
```

每个步骤支持：时长上限/下限、是否可跳过、是否可回退、进入/离开自动打点。被试端有一个**流程执行器**组件按此配置逐步渲染，断线重连后从 `sessions` 记录的当前步骤恢复。

---

## 五、模块详细设计

### 5.1 实验管理模块（一期）

- 实验创建：名称、编号、设计类型；因素与水平定义 → 系统自动生成条件组合（如2×2生成4个条件），也可手动增删；
- 组别管理：条件下建组，批量导入被试编号（粘贴或CSV）；
- 被试入口：研究者创建 enrollment 并发放可撤销链接 token；服务端解析 token 后直接定位实验版本、实验内编号与条件，被试不选择实验或组别；
- 顶栏常驻：被试编号、正计时器（relative_ms 的可视化）；**不显示实验条件与分组**——被试不应知道自己被分在哪组（2026-07-11 确认，条件信息仅研究者端可见）。

### 5.2 学习任务模块（分期实现）

**一期：**

- **阅读任务**：PDF由研究者自行上传，PDF.js在线预览，支持**高亮与批注**（标注动作本身作为 read_annotate 事件采集：标注类型、位置、内容、时间）；记录页码级停留与滚动深度；网页/富文本分段阅读同前；
- **视频任务**：两种素材来源——
  1. **自行上传**：服务端用 ffmpeg 自动转码压缩（H.264/720p 目标码率约1.5Mbps，源文件保留），自托管播放器可完整采集播放/暂停/拖动/倍速日志，且可配置禁用拖动、限定倍速；
  2. **第三方嵌入（如B站iframe）**：仅适合对播放行为数据无要求的场景——**第三方iframe播放器不向外暴露播放事件，平台只能记录页面停留，无法采集播放/暂停/拖动日志，也无法禁用其自带控件**。涉及视频行为分析的实验条件必须使用自传视频；
- **问卷步骤（外部链接嵌入）**：不内置问卷编辑器。流程中的 survey 步骤以 iframe 嵌入（或新窗口打开）外部问卷（问卷星/Qualtrics等），URL 自动拼接 `sub_num`、`exp_num`、`condition` 参数以便回收数据后按编号合并；平台记录问卷步骤的进入/离开时间。注意部分问卷平台禁止iframe嵌入（X-Frame-Options），需按所用平台实测，必要时改为新标签页打开+返回确认按钮；
- **写作任务**：富文本或纯文本编辑器，记录编辑操作流（插入/删除/粘贴的位置与长度）+ 定时全文快照，支持后期"写作过程重放"。

**二期：**

- **问题解决任务**：题干（可含图文）+ 作答区 + 多次提交与修改记录 + "AI回答采纳"**自动检测**：监听AI面板的复制事件与作答/写作区的粘贴事件，将粘贴内容与近期AI回复做相似度匹配（含改写后部分匹配），命中即打 ai_adopt 事件并记录来源 message_id 与相似度；被试跨应用粘贴外部内容时同样记录 paste 事件供分析甄别。

**三期：**

- **协作学习**：基于Supabase Realtime或WebSocket的聊天区（人-人 + 人-AI混合会话，沿用 ai_messages 的 peer/turn 字段设计）、共享文档协同编辑（可集成Yjs）；屏幕共享建议降级为"共享白板/共享文档"，WebRTC屏幕共享成本高且录制存储代价大，除非研究设计强依赖；
- **编程任务**：嵌入浏览器端IDE（如 CodeMirror + 沙箱执行，或 code-server），记录代码快照与运行/报错记录，AI交互复用统一模块。

### 5.3 AI辅助学习模块（一期核心）

**接入**：DeepSeek、豆包、Kimi 均提供 OpenAI 兼容接口，服务端用统一客户端封装，`model_configs` 表管理各家的 base_url、model、key（加密存储）。换模型 = 改配置。

**AI条件策略**——策略与模型配置均以不可变版本保存，实验发布后冻结。工程试点只实现 `none` 和 `free`：

```json
{
  "mode": "free",
  "provider_config_version_id": "...",
  "system_prompt": "你是苏格拉底式导师，只能通过提问引导…",
  "params": { "temperature": 0.7 }
}
```

策略在**服务端代理层强制执行**（前端只做展示），保证实验操纵不可被绕过。`none` 条件调用 AI 路由必须被拒绝；每次交互完整落库：请求、响应、实际模型、端点与参数快照、提示词版本、耗时、token数、轮次。

### 5.4 学习行为采集SDK（一期核心）

前端一个独立的 `tracker` 模块，页面全局挂载：

- **采集**：自动监听 visibilitychange（切屏）、click、路由变化；各任务组件通过 `track(event_type, detail)` 主动打点；
- **本地缓冲**：事件先写 IndexedDB 队列，每5秒或满50条批量 POST 到 `/api/events/batch`；失败指数退避重传；页面关闭时用 `sendBeacon` 兜底；
- **时间语义**：登录时可做 NTP 式握手估算 offset 与 RTT，但保留原始客户端时间与服务端接收时间；不能把 corrected_ts 单调作为正确性条件；
- **心跳**：每30秒一次，研究者端据此判断被试在线状态与掉线时点；
- **去重**：客户端 event_id + session_id 唯一约束，重传不产生重复行；每次页面加载创建 page_instance_id，页内 seq 用于排序。

### 5.5 数据管理与导出模块（一期）

- 研究者端按实验/条件/组/被试/时间段/事件类型筛选查询；
- 导出格式：**行为事件日志表**（对齐现有字段习惯：id, sub_num, time_stamp(relative), action, detail列展开, exp_num, exp_condition, app_version, date_time…）与**内容记录表**（AI对话+笔记+成果，含 chat_room/peer/turn/session_id 等协作字段），CSV 与 XLSX 双格式；
- 提供**行为编码映射配置**：研究者可定义 event_type → 分析编码（如 ENA 编码）的映射表，导出时附加编码列，减少人工编码工作量；
- 全库备份：每日自动 pg_dump 到对象存储。

### 5.6 研究者监控面板（二期）

实验进行中实时查看：在线被试列表、各自所在流程步骤、最近心跳、事件速率异常提醒（如某被试5分钟无任何事件）；支持单个被试会话的事件时间线查看。

---

## 六、可靠性、安全与伦理

- **断点恢复**：sessions 记录 current_step_key 和任务状态，刷新/断线重连后从服务端状态恢复；写作与作答内容随快照持久化；
- **时间分析**：服务器接收时间用于审计，客户端时间与 offset/RTT 用于估计行为时间，页内按 seq 排序；
- **数据安全**：平台仅保存全局匿名 participant_id；真实身份映射在研究者系统外维护。被试使用可撤销 enrollment token，HTTPS 全程；API key 服务端加密存储；
- **权限模型（多课题组）**：三级角色——**系统管理员**、**课题组负责人**、**研究者**。实验归属于课题组，RLS 按 research_group_id 与成员资格强制隔离；全局 participant_id 可复用但不能据此跨组查询；跨组实验共享需要显式授权；
- **伦理支持**：流程内置知情同意步骤（同意记录落库）；提供"删除某被试全部数据"操作以支持撤回参与；导出时可选择脱敏（隐藏姓名列）；
- **按键内容默认不采集**（只记输入节奏与长度变化），写作内容通过快照采集——避免误采密码等敏感输入。

### 6.5 部署方案（已确认）

**采用 Supabase 官方云 + 腾讯云前端/服务端 + 腾讯云反向代理加速**。数据出境合规由需求方自行与伦理委员会/科研管理部门确认。实施要点：

- Supabase 区域选择**新加坡或东京**（对国内延迟最低），开通付费订阅保障存储与性能；
- 腾讯云上用 Nginx 反向代理 Supabase 的 REST/Auth/Storage 端点，前端SDK的 `supabaseUrl` 指向代理域名；上线前压测代理链路（事件批量写入 + 研究者端查询）；
- 若代理链路实测不达标或后续合规要求变化，保留 **Plan B：Supabase Docker 自托管于腾讯云**——SDK代码零改动，仅切换环境变量，迁移用 pg_dump/restore 即可完成。

---

## 七、分期路线图

| 阶段 | 内容 | 产出标志 |
|---|---|---|
| **工程试点 MVP（先跑通代表性纵切）** | 匿名参与者/enrollment、两条件（none/free）、冻结版线性流程、平台内前后测、预压缩视频、短文本作答、AI代理、采集SDK、CSV导出、RLS隔离 | 验证一次视频学习×AI支持工程流程，可重建完整数据时间线 |
| **二期** | 问题解决任务（含AI采纳自动检测）、监控面板、条件分支增强、行为编码映射、AI策略扩展（限次/延迟/脚本，结合具体实验） | 覆盖更复杂实验范式 |
| **三期** | 协作学习（聊天+协同编辑）、编程任务（IDE）、语音笔记转写、写作过程重放工具 | 支撑CSCL与编程教育研究 |

---

## 八、决策记录与默认方案（v0.3）

**已确认决策：**

- 参与者为全平台可复用的匿名主键；实验数据通过 enrollment 隔离，真实身份映射不进入平台；
- 实验、流程、素材引用、AI策略与模型配置均发布即冻结，后续改动只能新建版本；
- 工程试点 AI 仅实现 none/free，conditional 留待有明确规则后实现；
- 问卷采用外部链接嵌入，不内置编辑器；
- 视频：自传（服务端转码压缩）+ 第三方嵌入并存；**涉及观看行为分析的实验条件一律使用自传视频**，第三方嵌入仅用于无行为数据要求的场景；
- PDF自行上传，在线预览+标注，标注作为事件采集；
- AI回答采纳通过复制/粘贴事件+相似度匹配自动检测；
- 部署：腾讯云 + Supabase官方云（代理加速），合规由需求方自行确认，自托管作为Plan B保留；
- 权限：系统管理员/课题组/研究者三级，数据按课题组隔离；
- 被试端全程不显示实验条件、分组、AI 策略模式与模型供应商信息；被试仅通过 enrollment token 链接进入，无项目/组别选择界面（2026-07-11 确认）。

**默认方案（如无异议按此执行）：**

1. 外部问卷关联：**URL参数自动带入 + 问卷首题要求被试填写编号**，双重冗余防错；问卷完成靠被试点击平台内"我已完成问卷"按钮推进流程（进入/返回时间均打点）；
2. 视频上传：单文件上限 **2GB**，转码目标 **720p / H.264 / ~1.5Mbps**（源文件保留，后续需要1080p可重转）；
3. PDF标注：一期支持**高亮 + 文字批注**两种；标注以事件数据（含选中文本、页码、位置）形式导出，不做"还原写回PDF文件"；
4. 被试库挂在**课题组**下，同组内多个实验可复用同一批被试编号（subjects 表增加 group_scope，被试-实验关系由 enrollments 中间表维护）。
