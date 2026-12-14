# omni-media-agent 代码库调查报告

> 生成日期：2026-12-11。调查范围：`core/`、`apps/`、`alembic/`、`tests/`、`configs/`、`docs/`。
>
> 标记约定：`[事实]` 有源码直接依据；`[推断]` 基于源码的合理推断；`[待确认]` 尚无证据、需进一步确认。

## 1. 项目概述

omni-media-agent 是一个「AI 内容矩阵自动化运营平台」：Agent 每日定时为多个垂类自媒体账号搜索选题、检索资料与配图、生成平台风格推文，经 AI 审核（可选人工审核）后发布到小红书（已实现）、抖音（占位）、Mock（离线演示）。

**实际实现状态**：单账号/单平台「选题→发布」闭环已跑通；LLM-as-Judge 质量闸门、调度器、状态机落库、管理台四页、以及**小红书 Playwright 发布适配器（含加密凭证 + 人工扫码重登录 + 幂等发布）均已实现**。抖音发布与 `fetch_metrics`（数据回流）未实现。

## 2. 技术栈清单

| 类别 | 技术 | 依据 |
|---|---|---|
| 语言 | Python 3.12（`requires-python >=3.12`） | `pyproject.toml` |
| 后端框架 | FastAPI | `apps/api/main.py` |
| Agent 编排 | LangGraph（`StateGraph` + `MemorySaver` 检查点） | `core/agents/graph.py` |
| ORM | SQLAlchemy 2.0（声明式） | `core/models/entities.py` |
| 数据库 | PostgreSQL 16（生产/迁移）、SQLite（单元测试） | `compose.yaml`、`tests/conftest.py` |
| 迁移 | Alembic | `alembic/` |
| 调度 | APScheduler 3（`BackgroundScheduler` + `CronTrigger`，进程内） | `core/scheduler/scheduler.py` |
| 缓存/队列 | **无**（无 Redis、无 Celery/Dramatiq） | 依赖清单、`compose.yaml` |
| 对象存储 | MinIO（S3 兼容，仅存生图产物） | `core/storage/objects.py`、`compose.yaml` |
| 浏览器自动化 | Playwright（登录 headed、发布 headless） | `core/accounts/xhs_login_page.py`、`core/publishers/xhs_page.py` |
| 加密 | `cryptography`/Fernet（版本前缀 `v1:`） | `core/security/credentials.py` |
| 外部 AI/搜索 | OpenAI 兼容 LLM、OpenAI GPT Image（`gpt-image-2`）、Tavily 搜索 | `core/agents/{llm,images,search}.py` |
| 前端 | React 19 + TypeScript + Vite 7 + Tailwind + shadcn/ui + TanStack Query | `apps/web/package.json` |
| 前端测试 | Vitest + Testing Library + MSW | `apps/web/package.json` |

## 3. 项目目录结构

```
omni-media-agent/
├── core/                      # 核心库（无独立部署）
│   ├── config.py              # Settings 配置
│   ├── alembic_config.py      # Alembic URL 注入
│   ├── models/                # entities.py(表) / schemas.py(DTO) / db.py(引擎)
│   ├── agents/                # LangGraph 流水线：graph/state/nodes/llm/search/images/progress
│   ├── publishers/            # base/mock/douyin/xhs/xhs_assets/xhs_errors/xhs_page
│   ├── accounts/              # credentials(仓库)/login(重登录状态机)/repository(账号)/xhs_login_page
│   ├── security/credentials.py# Fernet 加密 + 脱敏
│   ├── storage/objects.py     # MinIO 对象存储
│   └── scheduler/scheduler.py # APScheduler cron
├── apps/
│   ├── api/                   # FastAPI：main.py(全部 REST) / deps.py / account_credentials.py
│   ├── worker/main.py         # 调度进程入口
│   └── web/                   # React 管理台
├── configs/accounts.yaml      # 仅字段示例 + 测试夹具（运行时账号在 DB）
├── alembic/ + alembic.ini     # 数据库迁移
├── compose.yaml               # postgres + minio（仅基础设施）
├── tests/ + tests/integration/
└── docs/ + .superpowers/sdd/
```

## 4. 系统整体架构

三个进程边界：**API**（管理台后端）、**Worker**（调度）、**Web**（浏览器控制台）；基础设施 **PostgreSQL** + **MinIO** 由 Docker Compose 提供。

```mermaid
flowchart LR
    subgraph Host["宿主机（Python 进程）"]
        WEB["apps/web React 控制台<br/>Vite dev :3000"]
        API["apps/api FastAPI<br/>:8000"]
        WKR["apps/worker APScheduler<br/>python -m apps.worker.main"]
    end
    subgraph Infra["Docker Compose"]
        PG[("PostgreSQL 16<br/>accounts/content_jobs/…")]
        MINIO[("MinIO<br/>生成图片")]
    end
    EXT["外部: OpenAI LLM / GPT Image / Tavily / 小红书 creator"]

    WEB -- "HTTP /api (代理或 VITE_API_BASE)" --> API
    API --> PG
    API -- "后台任务 run_job / approve / retry" --> CORE["core.agents.graph.run_job"]
    WKR -- "cron → run_job" --> CORE
    CORE --> PG
    CORE --> EXT
    CORE -- "生图字节流" --> MINIO
    CORE -- "Playwright 发布" --> EXT
```

关键点 `[事实]`：没有任务队列/Redis/Celery。调度就是 `apps/worker/main.py` 里一个 `BackgroundScheduler`，注册每账号一个 cron job（`replace_existing=True`、`misfire_grace_time=3600`、每账号确定性 jitter 300–1800s）。API 的「手动触发」「人工通过」「重试」用 FastAPI `BackgroundTasks` 或同步调用，同样是**进程内**执行，非分布式。

## 5. 前后端模块职责

**后端 `core/`（库，非可部署）**

| 模块 | 职责 | 关键入口 |
|---|---|---|
| `models` | 表定义(`entities`)、DTO(`schemas`)、引擎/会话(`db`) | `Base`、`ContentJobRow`、`get_session()` |
| `agents` | 8 节点 LangGraph 流水线 + LLM/搜索/生图抽象 | `run_job()`、`build_pipeline()`、`node_*` |
| `publishers` | 平台发布适配层 + 注册表 | `get_adapter()`、`XhsAdapter.publish()` |
| `accounts` | 账号 CRUD、加密凭证、人工重登录状态机 | `AccountRepository`、`CredentialRepository`、`InteractiveLoginService` |
| `security` | Fernet 加密与标识脱敏 | `CredentialCipher`、`mask_identifier` |
| `storage` | MinIO 对象存储 | `get_object_store()`、`MinioObjectStore` |
| `scheduler` | cron 注册与日上限 | `start_scheduler()`、`load_stored_account_configs()` |

**后端 `apps/api`（可部署）**：`main.py` 持有全部 REST 端点（账号 CRUD/trigger、jobs 列表/详情/approve/reject/retry、health），`account_credentials.py` 持有凭证 + 重登录路由，`deps.py` 提供 `get_db`/`get_credential_cipher`/`get_interactive_login_service`。

**前端 `apps/web`**：4 个页面（Dashboard/Accounts/Jobs/Review），路由见 `App.tsx`。`lib/api.ts` 是唯一 API 客户端，带「后端不可达 → 降级 Mock 数据 + 可自动恢复」机制；`lib/types.ts` 完整镜像后端 DTO（含 10 态状态机、凭证 DTO）。

## 6. 核心业务流程追踪

### 6.1 用户与账号管理 `[事实]`
- 入口：`POST /accounts`（`apps/api/main.py:create_account`）→ `AccountRepository.create`（`core/accounts/repository.py`）写 `accounts` 表（`config_json` 存完整 `AccountConfig` JSON，`name/platform/vertical` 冗余为列）。
- 唯一可改字段是 `language`：`PATCH /accounts/{name}` → `AccountRepository.set_language`。其它字段需删除重建。
- 删除账号会级联删除凭证 + 登录历史（`AccountRepository.delete`，应用层删除，非 FK）。

### 6.2 内容生产任务创建 `[事实]`
- 三条入口都落到 `core/agents/graph.py:run_job(account, job_id=None)`：
  1. 定时：`scheduler._run_job_with_limit`（先查日上限 `_posts_today`）→ `run_job`；
  2. 手动：`POST /accounts/{name}/trigger` → `BackgroundTasks.add_task(run_job, account, job_id)`；
  3. 人工通过/重试：**不跑整条流水线**，只重放 `node_publish`（见 §6.7/6.11）。
- `run_job` 流程：生成 uuid → `init_db()` → 落 `ContentJobRow(PENDING)` → `build_pipeline()`（`MemorySaver` 检查点）→ `pipeline.stream(..., stream_mode="updates")` 逐节点流式执行 → 每节点用 `JobProgressRecorder.record()` 实时回写 `content_jobs.status` 并追加 `job_status_events` → 结束后回写 `state_json`/`judge_json`，`PUBLISHED` 时落 `publish_records`。

### 6.3 内容选题与去重 `[事实]`
- `node_discover`（`nodes.py`）：用 LLM（`_subject_candidates`）在账号关键词范围内挑 5 个「单一主体」候选，搜索仅作线索（`_search_hints`→`search_topics`），不再把网页标题当选题。模型选不出时退回关键词。历史主体（`_historical_topics`）作为排除项喂给模型。
- `node_dedup`：对候选做 `sha256(normalize(topic))` 指纹（`_topic_fingerprint`），与历史 `_historical_fingerprints` 比对，选第一个未写过的；全重复则加日期后缀。
- 垂类决定主体粒度与检索面/基本信息要求：`SUBJECT_KINDS`/`RESEARCH_ASPECTS`/`BASIC_FACTS` 三个字典（`nodes.py`）。

### 6.4 网络信息检索 `[事实]`
- `node_research`：围绕主体分 3 路（基本信息/冷知识）调 `SearchProvider.search_text`（`core/agents/search.py`），Tavily 实现 `POST api.tavily.com/search`；无 `OMNI_SEARCH_API_KEY` 时降级 `MockSearchProvider`。某一路失败只丢该路，URL 去重后累积进 `materials`。

### 6.5 图片获取或生成 `[事实]`
- `node_collect_images`：先 `search_images`（Tavily `include_images`，只收 https）取外链图，数量不足 `OMNI_IMAGE_TARGET_COUNT`（默认 4，上限 9）时用 `_generate_images` 补齐。
- 生图：`OpenAIImageGenerator`（`core/agents/images.py`）`POST {base}/images/generations`，返回 base64 → 写入 `MinioObjectStore.put`（`core/storage/objects.py`）→ 拿到公开 URL 才进流水线。缺 `OMNI_IMAGE_API_KEY` 或未配 MinIO 时安静跳过。

### 6.6 AI 内容撰写 `[事实]`
- `node_draft` → `_build_draft`：`LLMClient.complete` 按 `style_prompt` + 素材生成正文，再 `_headline` 生成标题（≤20 字）与标签（3–6 个），成稿语言由 `account.language` 统一（检索不限语言）。LLM 无 Key 时降级 `MockLLM`。

### 6.7 AI 自动审核与人工审核 `[事实]`
- `node_judge`：LLM-as-Judge 三维打分（accuracy/style/compliance 0–10）→ `JudgeScore`。
  - 不通过且 `revise_count<2` → `REVISE`（`node_revise` 用 feedback 重写后回 `draft`）；
  - 不通过且已达上限 → `FAILED`；
  - 通过且 `account.human_review` → `AWAITING_HUMAN`；否则 → `PUBLISHING`。
  - **打分调不通（超时/JSON 不成形）→ 一律 `AWAITING_HUMAN`**（不丢稿、不放行）。
- 人工介入：`POST /jobs/{id}/approve` / `/reject`（`main.py`），仅对 `AWAITING_HUMAN` 生效（`_require_awaiting_human`，否则 409）。approve 走 `_publish_job`（只跑 `node_publish`）。

### 6.8 内容发布 `[事实]`
- `node_publish` → `get_adapter(platform, account.name)` → `adapter.publish(draft, job_id)`。
- **Mock**：内存字典按 job_id 幂等（`MockAdapter`）。
- **XHS**：`XhsAdapter.publish`（`core/publishers/xhs.py`）→ 检查已有 `publish_records`（幂等短路）→ `_claim_job` 用 `publish_claim_token` 抢注 → 解密 `storage_state` → `collect_images`（`xhs_assets.py`）下载/校验 1–9 张图到临时目录 → `PlaywrightXhsPageDriver.publish`（`xhs_page.py`，headless Chromium）上传图片/填标题正文标签/点发布 → 以跳转到 `www.xiaohongshu.com/explore/<note_id>` 为成功信号 → `_persist_result` 落 `publish_records` 并置 `PUBLISHED`。
- **Douyin**：占位，`publish` 抛 `NotImplementedError`。

### 6.9 定时调度 `[事实]`
- `start_scheduler` 从 DB 读账号（`load_stored_account_configs`），每账号一个 `CronTrigger.from_crontab(cfg.cron)` job，`jitter=300–1800s`（`_jitter_for`，按账号名 CRC32 确定）、`misfire_grace_time=3600`、日上限 `max_posts_per_day`（`_run_job_with_limit`）。
- `apps/worker/main.py`：`init_db()` → `start_scheduler()` → `time.sleep(60)` 死循环阻塞。

### 6.10 发布结果回执 `[事实]`
- 回执落 `publish_records`（`platform_post_id`、`published_at`、`metrics_json`）。成功回执仅来自 XHS 发布后的 URL 跳转或 Mock。
- 互动数据回流 `fetch_metrics`：**XHS/Douyin 未实现（`NotImplementedError`）**，仅 Mock 有确定性伪随机实现。

### 6.11 失败处理、重试与状态流转 `[事实]`
- 节点异常：`run_job` 捕获后用 `_recover_state`（从 `MemorySaver` 检查点取最后成功状态）保留 topic/素材/草稿，状态置 `FAILED`，`error` 保留异常类型+摘要（截断 500 字）。
- LLM 客户端层重试：`_chat` 对 `TransportError` 与 `429/5xx` 等（`RETRYABLE_STATUS`）指数退避重试 3 次；4xx 不重试。`complete_json` 对 JSON 解析失败额外重试 1 次。
- XHS 发布**不自动重试**：提交后结果未知（`XhsPublishUnknownError`）→ `ALERT`，禁止自动重发；登录态过期（`XhsSessionExpiredError`）→ `FAILED` 且把凭证置 `expired`。
- 人工重试：`POST /jobs/{id}/retry`（`main.py`）仅对 `FAILED` 且无 `publish_records` 且非 `ALERT` 的工单生效；XHS 账号重试前先 `check_session()`，无有效会话直接 409 提示重新登录。重试用已生成草稿重发一次，`retry_count+1`。

**核心状态机**（10 态，`core/models/schemas.py:JobStatus`）：

```mermaid
stateDiagram-v2
    [*] --> pending
    pending --> researching: discover/dedup/research
    researching --> drafting: collect_images
    drafting --> reviewing: draft
    reviewing --> revise: judge 不合格(≤2次)
    reviewing --> awaiting_human: 通过且 human_review / judge不可用
    reviewing --> publishing: 通过且自动
    revise --> reviewing: 重写回 draft
    awaiting_human --> publishing: approve
    awaiting_human --> failed: reject
    publishing --> published: 发布成功
    publishing --> failed: 安全错误/会话过期
    publishing --> alert: 结果未知
    failed --> publishing: retry(仅XHS/Mock)
    published --> [*]
    failed --> [*]
    alert --> [*]
```

> **10 态均已使用，无一死状态**。`revise` 为瞬时态（judge 置 `revise` 后 `node_revise` 立即回写 `reviewing`），但会真实落库进 `job_status_events`（note=「AI 审稿」）。

**流水线调用时序**（一次 `run_job`）：

```mermaid
sequenceDiagram
    participant S as Scheduler/Trigger
    participant G as run_job(graph.py)
    participant N as 8 nodes(nodes.py)
    participant P as JobProgressRecorder
    participant DB as PostgreSQL/SQLite
    participant Ext as LLM/Tavily/Image/Publisher

    S->>G: run_job(account)
    G->>DB: 落 ContentJobRow(PENDING)
    G->>P: record(PENDING,"任务创建")
    G->>G: build_pipeline(MemorySaver)
    loop stream_mode=updates 逐节点
        G->>N: 当前节点(state)
        N->>Ext: LLM/搜索/生图/发布
        N-->>G: 增量 update(status,…)
        G->>P: record(status, note=阶段名)
    end
    G->>G: _recover_state / 异常置 FAILED
    G->>DB: 回写 state_json/judge_json/status + publish_records
    G->>P: record(终态)
```

## 7. Agent 工作流（LangGraph）

- **图结构**（`core/agents/graph.py:build_pipeline`）：`StateGraph(PipelineState)`，8 节点线性 + `judge` 后的条件路由 + `revise→draft` 环回：

```mermaid
flowchart LR
    discover --> dedup --> research --> collect_images --> draft --> judge
    judge -- "REVISE" --> revise --> draft
    judge -- "PUBLISHING" --> publish --> END
    judge -- "FAILED/AWAITING_HUMAN" --> END
```

- **State**：`PipelineState`（`state.py`，`TypedDict, total=False`），字段 `job_id/account/topic_candidates/topic/materials/draft/judge/revise_count/status/error/publish_result`。节点返回增量 dict，LangGraph 合并。
- **节点职责与状态更新**（`nodes.py`）：见 §6.3–6.8。注意 `status` 是粗粒度（多个节点共用一个 `JobStatus`），真正区分阶段靠 `job_status_events.note`（`_STAGE_NOTES`：选题发现/选题去重/资料检索/配图收集/初稿生成/AI 审稿/稿件修订/平台发布）。
- **Prompt 组织**：**无独立 prompt 文件/模板系统**，全部内联在 `nodes.py`（system+prompt 拼字符串），语言约束通过 `_language_rule`/`LANGUAGE_NAMES` 注入。
- **Tool 定义**：无 LangGraph `tool` 节点 / 无 function-calling。外部能力通过 `Protocol` 抽象（`LLMClient`/`SearchProvider`/`ImageGenerator`/`PublisherAdapter`/`ObjectStore`/`XhsPageDriver`/`XhsLoginDriver`）+ 环境变量工厂（`get_llm/get_search_provider/get_image_generator/get_object_store/get_adapter`）选择实现。
- **异常/中断/恢复**：单节点异常→`run_job` 兜底 `FAILED`；`_recover_state` 从 `MemorySaver` 检查点取回最后成功状态。**断点续跑仅限同进程内**（`MemorySaver` 是内存检查点，不落库）；跨进程的「恢复」其实是靠 `content_jobs.state_json` 手工序列化的状态，用于**展示/approve/retry**，**不能真正从中断的中间节点继续执行**。`[事实][推断]`
- **人工审核介入**：judge 通过且 `human_review=true` → `AWAITING_HUMAN` 停住；`approve` 只重放 `node_publish`（不重跑选题/撰稿）。

## 8. 数据模型及关系

6 张表（`core/models/entities.py` + `alembic/versions/*`）：

```mermaid
erDiagram
    accounts ||--o{ content_jobs : "account_name(仅字符串，无FK)"
    accounts ||--o| account_credentials : "account_name(仅字符串，无FK)"
    accounts ||--o{ interactive_logins : "account_name(仅字符串，无FK)"
    content_jobs ||--o{ job_status_events : "id → job_id (FK CASCADE)"
    content_jobs ||--o| publish_records : "id → job_id (FK 唯一)"

    accounts {
        int id PK
        string name UK
        string platform
        string vertical
        text config_json
        string status
        datetime created_at
    }
    account_credentials {
        string account_name PK
        string platform
        text login_identifier_encrypted
        text password_encrypted
        text storage_state_encrypted
        string session_status
        datetime session_updated_at
        text last_login_error
    }
    interactive_logins {
        string id PK
        string account_name
        string status
        text error
        datetime finished_at
    }
    content_jobs {
        string id PK
        string account_name
        string status
        text topic
        text state_json
        text judge_json
        text error
        int retry_count
        string publish_claim_token
        datetime publish_claimed_at
    }
    job_status_events {
        int id PK
        string job_id FK
        string status
        text note
        text error
        datetime created_at
    }
    publish_records {
        int id PK
        string job_id FK_UK
        string platform
        string platform_post_id
        datetime published_at
        text metrics_json
    }
```

关键点 `[事实]`：
- **真正的数据库外键只有两条**：`job_status_events.job_id → content_jobs.id`（`ON DELETE CASCADE`）和 `publish_records.job_id → content_jobs.id`。`account_name` 是**应用层松散连接键，无 FK 约束**；删除账号时由 `AccountRepository.delete` 手工级联删除凭证/登录记录。
- 约束：`accounts.name` 唯一；`account_credentials.account_name` 主键（一账号一凭证）；`interactive_logins` 有**部分唯一索引**（`account_name` 在 `status IN ('pending','waiting_for_user')` 时唯一）；`publish_records.job_id` 唯一（幂等核心）。
- 索引：`content_jobs.account_name`、`job_status_events.job_id`、`publish_records.job_id`（唯一，经 `0009` 迁移把普通+唯一两个索引合并成一个）。
- 状态字段：`content_jobs.status`（10 态）、`account_credentials.session_status`（missing/valid/expired/login_in_progress/error）、`interactive_logins.status`（pending/waiting_for_user/succeeded/failed/timed_out）、`accounts.status`（默认 "active"，**从未被读取/更新**，见 §13）。
- 迁移机制：Alembic 9 个版本（`0001` baseline → `0009`），`env.py` 用 `Settings().database_url` + `Base.metadata`。**同时** API/worker 启动和 `run_job` 仍调 `init_db()`（`Base.metadata.create_all`），与 Alembic 并存（迁移 `0008` 为此加了 `has_table` 守卫）。
- 测试 vs 生产库差异：单元/API 测试用**一次性 SQLite 文件**（`conftest.py` 在任何 core 导入前设 `DATABASE_URL`，并强制空掉所有外部 Key 环境变量）；PostgreSQL 迁移用**独立 `_test` 数据库 + 随机 schema** 验证（`tests/integration/test_postgres_migrations.py`，需 `POSTGRES_TEST_URL`）。

## 9. 外部服务与基础设施（已接入 vs 预留）

| 服务 | 状态 | 依据 |
|---|---|---|
| PostgreSQL 16 | **已接入**（生产数据 + 迁移） | `compose.yaml`、`alembic` |
| SQLite | 已接入（仅测试/降级默认） | `db.py` 默认 URL |
| MinIO/S3 | **已接入**（仅生图产物，匿名可读桶） | `core/storage/objects.py` |
| Playwright | **已接入**（登录 headed / 发布 headless） | `xhs_login_page.py`、`xhs_page.py` |
| APScheduler | **已接入**（进程内 cron） | `scheduler.py` |
| OpenAI 兼容 LLM | **已接入**（`OMNI_LLM_*`） | `llm.py` |
| OpenAI GPT Image | **已接入**（`OMNI_IMAGE_*`） | `images.py` |
| Tavily 搜索 | **已接入**（`OMNI_SEARCH_API_KEY`） | `search.py` |
| 小红书发布/登录 | **已接入**（Playwright web 自动化） | `publishers/xhs*`、`accounts/xhs_login_page` |
| 抖音发布 | **预留/占位**（`NotImplementedError`） | `douyin.py` |
| 数据回流 fetch_metrics | **预留/未实现**（XHS/Douyin） | `xhs.py:142`、`douyin.py:31` |
| Redis / Celery / Dramatiq | **未使用**（架构文档 §7 曾建议，未落地） | 依赖清单、`compose.yaml` |
| 账号暂停/风控（status） | **未实现**（字段存在，无读写逻辑） | `entities.py`、`scheduler.py` |

## 10. 功能与代码映射

| 业务模块 | 功能 | 前端 | 后端 | 数据模型 | 核心实现 | 测试 |
|---|---|---|---|---|---|---|
| 账号 | 列表/创建/改语言/删除 | `pages/Accounts.tsx`、`components/accounts/AccountFormModal.tsx`、`AccountDrawer.tsx` | `apps/api/main.py` | `accounts` | `AccountRepository`(`core/accounts/repository.py`) | `test_account_repository.py`、`test_api.py` |
| 账号 | 手动触发 | `components/accounts/AccountCard.tsx`(触发) | `POST /accounts/{name}/trigger` | `content_jobs` | `run_job`(后台任务) | `test_api.py::test_trigger_and_get_job` |
| 账号 | 语言切换 | `AccountDrawer.tsx` | `PATCH /accounts/{name}` | `accounts.config_json` | `AccountRepository.set_language` | `test_account_repository.py`、`test_api.py` |
| 凭证 | 保存/脱敏读取 | `XhsSessionPanel.tsx` | `account_credentials.py` | `account_credentials` | `CredentialRepository` + `CredentialCipher` | `test_credentials.py`、`test_account_credentials_api.py` |
| 重登录 | 扫码登录+轮询 | `XhsSessionPanel.tsx` | `POST/GET /accounts/{name}/xhs/login` | `interactive_logins` | `InteractiveLoginService` + `PlaywrightXhsLoginDriver` | `test_interactive_login.py` |
| 选题 | 单一主体候选 | — | `node_discover` | `content_jobs.topic` | `_subject_candidates`/`SUBJECT_KINDS` | `test_subject_focus.py` |
| 去重 | 历史主体指纹 | — | `node_dedup` | `content_jobs.topic` | `_topic_fingerprint`/`_historical_fingerprints` | `test_mock_pipeline.py`、`test_subject_focus.py` |
| 检索 | 文本/图片 | — | `node_research`/`node_collect_images` | `content_jobs.state_json.materials` | `TavilyProvider`/`MockSearchProvider` | `test_image_pipeline.py` |
| 生图 | GPT Image + 落库 | — | `node_collect_images` | `state_json.materials` | `OpenAIImageGenerator` + `MinioObjectStore` | `test_image_generation.py`、`test_image_pipeline.py`、`test_object_store.py` |
| 撰稿 | 正文/标题/标签 | `components/review/DraftPreview.tsx` | `node_draft`/`_build_draft` | `state_json.draft` | `OpenAICompatibleLLM`/`MockLLM` | `test_draft_language.py`、`test_subject_focus.py` |
| 审核 | AI 三维打分 | `components/review/SummaryCard.tsx` | `node_judge` | `content_jobs.judge_json` | `JudgeScore` | `test_pipeline_resilience.py`、`test_subject_focus.py` |
| 人工审核 | approve/reject | `pages/Review.tsx`、`components/review/*` | `POST /jobs/{id}/approve|reject` | `content_jobs.status` | `_publish_job`/`_require_awaiting_human` | `test_api.py`、`test_xhs_adapter.py` |
| 发布 | Mock/XHS | — | `node_publish` | `publish_records` | `MockAdapter`/`XhsAdapter`/`DouyinAdapter` | `test_mock_pipeline.py`、`test_xhs_adapter.py`、`test_xhs_page.py`、`test_xhs_assets.py` |
| 调度 | cron+日上限 | `components/accounts/ScheduleTimeline.tsx`、`CronCountdown.tsx` | `start_scheduler` | `accounts.cron`/`max_posts_per_day` | `scheduler.py` | 无直接单测（`test_api.py` 间接） |
| 工单列表/详情/历史 | 看板/表格/抽屉 | `pages/Jobs.tsx`、`components/jobs/*`、`JobDrawer.tsx` | `GET /jobs`、`GET /jobs/{id}` | `content_jobs`+`job_status_events` | `_job_history`/`_public_state` | `test_api.py`、`test_job_progress.py` |
| 重试发布 | 失败重发 | `components/Modals.tsx` | `POST /jobs/{id}/retry` | `content_jobs` | `_require_retryable`/`_require_platform_session` | `test_api.py`、`test_xhs_adapter.py` |

## 11. 测试体系

- **后端 pytest**：`tests/` 21 个测试文件，约 190 个用例（含 `tests/integration/test_postgres_migrations.py` 的 opt-in PG 迁移测试）。`conftest.py` 隔离 SQLite + 强制 Mock 降级。
- 覆盖面（按文件）：schema/枚举、配置、加密凭证、账号仓库、凭证 API、LLM 重试、搜索/生图/图片流水线、选题聚焦、语言约束、流水线韧性、Mock 端到端、XHS 资产下载（SSRF/体积/格式/清理）、XHS 页面驱动、XHS 适配器（幂等/claim/告警/会话过期）、进度记录、对象存储、PG 迁移。
- **前端 Vitest**：`App.test.tsx`、`lib/api.test.ts`、`pages/{Jobs,Review}.test.tsx`、`components/{accounts/*,jobs/JobsBoard}.test.tsx`、`hooks/use-mobile.test.tsx`。已配 `test` script（`vitest run`）、`msw` mock server。
- 调度器的 `_jitter_for`/`_posts_today`/日上限逻辑无独立单测。`[事实]`

## 12. 架构设计与实现之间的差异

| # | 文档说法 | 实际实现 | 性质 |
|---|---|---|---|
| 1 | README Roadmap：小红书/抖音发布「当前为 Mock adapter」（未勾选） | **XHS 发布已完整实现**（Playwright + 幂等 + 告警），抖音仍占位 | 文档滞后（已修正） |
| 2 | README Roadmap：「账号矩阵 + 加密凭证存储」未勾选 | 已实现（账号 CRUD + Fernet 加密凭证 + 重登录） | 文档滞后（已修正） |
| 3 | README 代码结构：「9 态工单状态机」/ Dashboard「9 态」 | 实为 **10 态** | 文档滞后（已修正） |
| 4 | `docs/architecture.md` §7：队列 + worker（Celery/Dramatiq） | APScheduler `BackgroundScheduler` 进程内 cron，无队列 | 设计未落地（已修正） |
| 5 | `docs/architecture.md` §8：前端 Next.js | React 19 + Vite | 设计未落地（已修正） |
| 6 | `docs/architecture.md` §2/§5：账号 `status: active/paused/risk_controlled`、健康分、自动暂停 | `accounts.status` 字段存在但**从未读写**，无健康分/暂停逻辑 | 设计未落地（已标注） |
| 7 | `docs/architecture.md`：LangGraph「Checkpoint 持久化」、可回放 | 使用 `MemorySaver`（内存检查点），持久化靠手工 `state_json`；断点续跑仅限同进程 | 设计偏差（已修正） |
| 8 | `AGENTS.md`：「No frontend test runner is configured」 | 已配 Vitest（`npm test`） | 文档滞后（已修正） |
| 9 | `docs/architecture.md` §2：`fetch_metrics` 数据回流 | XHS/Douyin `fetch_metrics` 未实现 | 设计未落地（README 已正确标注未勾选） |

> 上表「已修正/已标注」指 2026-12-11 本轮同步修正（对应文件均保留 `*_bk.md` 备份）。

## 13. 技术债务 / 待改进点

1. **`accounts.status` 死字段**：设计中的账号暂停/风控未实现，调度器对 `active/paused` 无区分。`[事实]`
2. **`Settings` 死字段**：`llm_api_key/llm_base_url/llm_model/search_api_key` 在 `config.py` 定义但从未被消费（`get_llm`/`get_search_provider` 直接读环境变量），只有 `database_url/credential_key/cors_origins` 被真正使用。`[事实]`
3. **CORS 缺 `PATCH`**：`allow_methods=["GET","POST","DELETE","OPTIONS"]`，但 `PATCH /accounts/{name}` 存在；同源 Vite 代理下无碍，跨域（`VITE_API_BASE`）时语言切换会被预检拦截。`[事实]`（影响等级：低，需实机确认）
4. **`create_all` 与 Alembic 并存**：启动仍 `init_db()` 建表，可能绕过版本化迁移（`0008` 迁移已为此加守卫，属有意兼容）。`[事实]`
5. **Prompt 无统一维护机制**：所有 prompt 内联硬编码在 `nodes.py`，无版本/模板/测试化 prompt 资产，修改需改代码。`[事实]`
6. **断点续跑受限**：`MemorySaver` 不持久化，进程崩溃后无法从中间节点继续，只能靠 `state_json` 人工 approve/retry。`[事实]`
7. **调度器无单测**：`_jitter_for`/`_posts_today`/日上限跳过逻辑无直接覆盖。`[事实]`
8. **`OMNI_ACCOUNTS_CONFIG` 疑似残留**：`conftest.py` 设置该变量，但生产代码不读它（`scheduler` 用硬编码 `DEFAULT_CONFIG_PATH` 与 DB 读取）；YAML 加载 `load_account_configs` 现在仅测试使用。`[推断]`
9. **`fetch_metrics` 无数据回流**：README 数据看板/选题回流相关能力整体缺失。`[事实]`
10. **Douyin 完全占位**：多平台矩阵目前仅「Mock + XHS」两真一路。

## 14. 尚未确认的问题

1. **CORS `PATCH` 缺失**（§13.3）：是否确认为 bug 并修复，还是因默认走同源代理而忽略？
2. **`accounts.status`/账号暂停**：设计文档有明确语义，是否需要本周期补实现，还是确认推迟？
3. **断点续跑**：是否计划把 `MemorySaver` 换成持久化检查点（如 `SqliteSaver`/PG），以支持真正的崩溃恢复？
4. **`Settings` 死字段与 `OMNI_ACCOUNTS_CONFIG` 残留**：是否清理？
5. **外部服务的真实接入状态**：`.env` 未提交，无法确认实际是否已配置 `OMNI_LLM_API_KEY`/`OMNI_SEARCH_API_KEY`/`OMNI_IMAGE_API_KEY`/`OMNI_MINIO_*`——代码支持，但**运行时是否真正接通外部服务属于待确认**（默认无 Key 时全部走 Mock）。
