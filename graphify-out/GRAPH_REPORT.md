# Graph Report - omni-media-agent  (2026-12-11)

## Corpus Check
- 157 files · ~67,471 words
- Verdict: corpus is large enough that graph structure adds value.
- Unclassified: 6 file(s) not represented in the graph (top: (none) 3, .example 1, .ini 1)

## Summary
- 2068 nodes · 5299 edges · 103 communities (61 shown, 42 thin omitted)
- Extraction: 90% EXTRACTED · 10% INFERRED · 0% AMBIGUOUS · INFERRED: 547 edges (avg confidence: 0.92)
- Token cost: 168,173 input · 0 output

## Community Hubs (Navigation)
- 账号管理前端组件
- XHS 发布者修复报告
- 模块初始化与基类
- 调度与 Worker 编排
- 账号登录服务
- LLM 客户端
- API 主路由
- 账号仓储与端点
- 任务抽屉与空状态组件
- 数据模型 Schema
- Alembic 迁移环境
- 任务筛选栏组件
- MinIO 对象存储
- API 依赖注入
- 账号卡片与头像组件
- 凭证仓储
- LLM 客户端实现
- 应用与错误处理组件
- Cron 倒计时组件
- XHS 图片下载
- API 集成测试
- 任务进度记录
- Playwright 登录驱动
- 内容智能体节点
- 前端 App 组件
- 搜索提供商
- 前端运行时依赖
- 图片生成与收集
- 图片生成器
- 智能体状态
- 草稿与评审节点
- XHS 页面测试
- 任务看板组件
- 前端开发依赖
- 账号表单弹窗
- Docker Compose 配置
- 前端 UI 依赖
- TSConfig App 配置
- 凭证 API 端点
- 数据库迁移脚本
- TSConfig Node 配置
- 资源清理与下载
- 组件路径别名
- XHS 图片收集与校验
- 发布记录与适配器测试
- SSRF 防护校验
- 账号创建请求校验
- DNS 固定传输层
- ESLint 配置
- 配额环与评审摘要组件
- XHS 页面驱动与错误
- 浏览器测试桩
- 内容流水线构建
- 账号配置
- 登录页与会话错误
- 凭证加密
- Agent 文档
- 主题聚焦清理
- XHS 页面驱动接口
- HTTP 测试桩
- Vite 配置
- NPM 脚本
- TSConfig 根配置
- 对象存储接口
- 发布任务唯一性迁移
- 凭证校验路由
- 测试环境桩
- 发布索引迁移
- Tailwind 配置
- 公网 DNS 测试
- 下载超时测试
- 定位器测试桩
- 依赖 class-variance-authority
- 依赖 clsx
- 依赖 input-otp
- 依赖 radix-accordion
- 依赖 radix-collapsible
- 依赖 radix-context-menu
- 依赖 radix-dropdown-menu
- 依赖 radix-hover-card
- 依赖 radix-label
- 依赖 radix-slider
- 依赖 radix-switch
- 依赖 radix-tabs
- 依赖 radix-toggle
- 依赖 radix-toggle-group
- 依赖 react-hook-form
- 依赖 react-resizable-panels
- 依赖 recharts
- 依赖 zod
- 空状态雷达插图
- 品牌 Logo
- 背景噪声纹理
- 孤立节点 包元数据

## God Nodes (most connected - your core abstractions)
1. `JobStatus` - 78 edges
2. `Platform` - 70 edges
3. `cn()` - 69 edges
4. `AccountConfig` - 57 edges
5. `XhsAdapter` - 49 edges
6. `DraftContent` - 48 edges
7. `ContentJobRow` - 46 edges
8. `CredentialRepository` - 41 edges
9. `CredentialCipher` - 41 edges
10. `Vertical` - 37 edges

## Surprising Connections (you probably didn't know these)
- `Publisher 发布适配层` --semantically_similar_to--> `PublisherAdapter（发布适配层 Protocol）`  [INFERRED] [semantically similar]
  README.md → docs/architecture.md
- `test_job_status_completeness()` --uses--> `JobStatus`  [INFERRED]
  tests/test_schemas.py → core/models/schemas.py
- `Content Agent（内容生产 Agent）` --semantically_similar_to--> `内容生产流水线 Content Agent`  [INFERRED] [semantically similar]
  README.md → docs/architecture.md
- `Account Hub（账号矩阵管理）` --semantically_similar_to--> `Account Hub（账号矩阵管理）`  [INFERRED] [semantically similar]
  README.md → docs/architecture.md
- `Scheduler & Orchestration（调度与编排）` --semantically_similar_to--> `Scheduler（调度）`  [INFERRED] [semantically similar]
  README.md → docs/architecture.md

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **Content Agent 内容生产流水线节点** — docs_architecture_contentagent_pipeline, docs_architecture_discover, docs_architecture_dedup, docs_architecture_research, docs_architecture_collect_images, docs_architecture_draft, docs_architecture_judge, docs_architecture_revise, docs_architecture_publish, docs_architecture_human_review [INFERRED 0.85]
- **PostgreSQL/XHS Publisher MVP 组件** — docs_superpowers_plans_2026_08_04_postgres_xhs_publisher_credentialcipher, docs_superpowers_plans_2026_08_04_postgres_xhs_publisher_credentialrepository, docs_superpowers_plans_2026_08_04_postgres_xhs_publisher_interactiveloginservice, docs_superpowers_plans_2026_08_04_postgres_xhs_publisher_xhspagedriver, docs_superpowers_plans_2026_08_04_postgres_xhs_publisher_download_images, docs_superpowers_plans_2026_08_04_postgres_xhs_publisher_xhssessionpanel, docs_superpowers_specs_2026_08_04_postgres_xhs_publisher_design_xhsadapter, docs_superpowers_specs_2026_08_04_postgres_xhs_publisher_design_fernet_encryption, docs_superpowers_specs_2026_08_04_postgres_xhs_publisher_design_accountcredentialrow, docs_superpowers_specs_2026_08_04_postgres_xhs_publisher_design_interactiveloginrow, docs_superpowers_specs_2026_08_04_postgres_xhs_publisher_design_postgres_compose [INFERRED 0.85]
- **XHS MVP 冒烟测试关键步骤** — docs_xhs_mvp_smoke_test_encrypted_value_check, docs_xhs_mvp_smoke_test_expiry_transaction, docs_xhs_mvp_smoke_test_controlled_fault_regression [INFERRED 0.80]

## Communities (103 total, 42 thin omitted)

### Community 0 - "账号管理前端组件"
Cohesion: 0.06
Nodes (82): Props, formatTimestamp(), isNotFound(), LOGIN_LABELS, SESSION_LABELS, XhsSessionPanel(), API_BASE, ApiError (+74 more)

### Community 1 - "XHS 发布者修复报告"
Cohesion: 0.05
Nodes (59): Final Fix Report: PostgreSQL/XHS Publisher Review Wave, SDD Ledger (PostgreSQL/XHS Publisher), Task 8 Report: Integration Verification and Operator Documentation, Omni Media Agent 管理台 HTML shell（入口 /src/main.tsx）, apps/web 管理台 README, Mission Control 深空控制台（apps/web）, 前端 Mock 降级模式, Vite /api 代理与本地 CORS (+51 more)

### Community 2 - "模块初始化与基类"
Cohesion: 0.07
Nodes (27): Base, XhsPublishUnknownError, XhsAdapter, cipher(), clear_adapter_registry(), ContendingPageDriver, downloaded_images(), _draft() (+19 more)

### Community 3 - "调度与 Worker 编排"
Cohesion: 0.05
Nodes (18): trigger_account(), main(), _reconcile_xhs_state(), run_job(), _serialize_state(), _ensure_sqlite_dir(), get_engine(), get_session() (+10 more)

### Community 4 - "账号登录服务"
Cohesion: 0.07
Nodes (20): InteractiveLoginService, LoginAlreadyRunningError, XhsLoginDriver, InteractiveLoginRow, InteractiveLoginPublic, LoginStatus, cipher(), FailingLoginDriver (+12 more)

### Community 5 - "LLM 客户端"
Cohesion: 0.06
Nodes (25): _configured_temperature(), _configured_timeout(), _extract_json(), get_llm(), MockLLM, OpenAICompatibleLLM, chat_ok(), _client_running() (+17 more)

### Community 6 - "API 主路由"
Cohesion: 0.09
Nodes (27): approve_job(), create_account(), _dump_state(), get_job(), _get_job_or_404(), health(), _iso_utc(), _job_history() (+19 more)

### Community 7 - "账号仓储与端点"
Cohesion: 0.08
Nodes (16): delete_account(), AccountAlreadyExistsError, AccountRepository, AccountRow, load_stored_account_configs(), _account(), client(), _account() (+8 more)

### Community 8 - "任务抽屉与空状态组件"
Cohesion: 0.08
Nodes (34): EmptyState(), Props, DrawerBody(), fmtTime(), JobDrawer(), Props, ScoreBar(), Section() (+26 more)

### Community 9 - "数据模型 Schema"
Cohesion: 0.07
Nodes (14): DraftContent, Metrics, PublishResult, get_adapter(), PublisherAdapter, DouyinAdapter, MockAdapter, _account() (+6 more)

### Community 10 - "Alembic 迁移环境"
Cohesion: 0.06
Nodes (14): set_database_url(), _load_local_dotenv(), Settings, _database_url_with_schema(), _new_schema_name(), _require_random_test_schema(), _require_test_database(), test_alembic_upgrade_creates_xhs_mvp_schema() (+6 more)

### Community 11 - "任务筛选栏组件"
Cohesion: 0.08
Nodes (36): ABNORMAL_SET, AccountSelect(), ACTIVE_SET, Chip(), ChipProps, FilterBar(), FlipCount(), Props (+28 more)

### Community 12 - "MinIO 对象存储"
Cohesion: 0.07
Nodes (18): get_object_store(), MinioObjectStore, ObjectStoreError, _public_read_policy(), _secure_flag(), suffix_for_content_type(), FakeMinio, FakeResponse (+10 more)

### Community 13 - "API 依赖注入"
Cohesion: 0.07
Nodes (16): get_credential_cipher(), get_interactive_login_service(), get_settings(), CredentialCipher, CredentialConfigurationError, credential_key(), SuccessfulLoginDriver, test_credential_post_openapi_declares_request_body() (+8 more)

### Community 14 - "账号卡片与头像组件"
Cohesion: 0.12
Nodes (35): AccountAvatar(), AccountCard(), Props, Row(), AccountDrawer(), Block(), DrawerBody(), Props (+27 more)

### Community 15 - "凭证仓储"
Cohesion: 0.11
Nodes (14): CredentialRepository, AccountCredentialRow, CredentialPublic, CredentialSecrets, Platform, SessionStatus, mask_identifier(), session() (+6 more)

### Community 16 - "LLM 客户端实现"
Cohesion: 0.07
Nodes (20): LLMClient, _build_draft(), _clean_tags(), _draft_tags(), _generate_images(), _headline(), _historical_fingerprints(), _historical_topics() (+12 more)

### Community 17 - "应用与错误处理组件"
Cohesion: 0.09
Nodes (30): ErrorBanner(), ErrorBoundary, Props, State, Layout(), NAV, Sidebar(), GlobalSearch() (+22 more)

### Community 18 - "Cron 倒计时组件"
Cohesion: 0.09
Nodes (34): CronCountdown(), nextRun(), pad(), parseDailyCron(), Props, Sparkline(), useTriggerAccount(), AccountHealthCard() (+26 more)

### Community 19 - "XHS 图片下载"
Cohesion: 0.09
Nodes (18): download_images(), FakeClient, FakeResponse, test_collect_images_reads_our_own_bucket_without_an_http_download(), test_download_errors_do_not_expose_source_query_tokens(), test_download_images_accepts_opted_in_loopback_jpeg(), test_download_images_cleans_partial_files_when_a_stream_fails(), __init__() (+10 more)

### Community 20 - "API 集成测试"
Cohesion: 0.08
Nodes (24): _failed_job_with_a_draft(), test_accounts_lists_only_stored_accounts(), test_approve_reject_flow(), test_create_account_defaults_to_chinese_output(), test_create_account_persists_the_full_config(), test_create_account_rejects_a_duplicate_name(), test_create_account_rejects_unusable_configuration(), test_delete_account_stops_scheduling_and_triggering() (+16 more)

### Community 21 - "任务进度记录"
Cohesion: 0.11
Nodes (15): JobProgressRecorder, JobStatusEventRow, JobStatus, _account(), _events(), _seed_job(), session_factory(), _status_of() (+7 more)

### Community 22 - "Playwright 登录驱动"
Cohesion: 0.07
Nodes (10): PlaywrightXhsLoginDriver, FakeLoginBrowser, FakeLoginContext, FakeLoginPage, FakeLoginPlaywright, FakePlaywrightContextManager, _install_fake_playwright(), test_all_authentication_signals_can_complete_login() (+2 more)

### Community 23 - "内容智能体节点"
Cohesion: 0.13
Nodes (17): node_discover(), node_research(), _account(), RecordingLLM, RecordingSearch, _state(), test_discover_asks_for_one_concrete_subject_per_post(), test_discover_falls_back_to_keywords_when_the_model_gives_nothing() (+9 more)

### Community 24 - "前端 App 组件"
Cohesion: 0.11
Nodes (23): App(), account, failedJob, renderApp(), account, jobs, renderDrawer(), renderForm() (+15 more)

### Community 25 - "搜索提供商"
Cohesion: 0.09
Nodes (11): get_search_provider(), MockSearchProvider, SearchProvider, _slug(), TavilyProvider, Material, _tavily_with(), handler() (+3 more)

### Community 26 - "前端运行时依赖"
Cohesion: 0.06
Nodes (35): dependencies, cmdk@^1.1.1, date-fns@^4.1.0, embla-carousel-react@^8.6.0, framer-motion@^12.43.0, lucide-react@^0.562.0, @radix-ui/react-aspect-ratio@^1.1.8, @radix-ui/react-checkbox@^1.3.3 (+27 more)

### Community 27 - "图片生成与收集"
Cohesion: 0.15
Nodes (17): GeneratedImage, node_collect_images(), _account(), FakeGenerator, FakeSearch, FakeStore, _image(), _state() (+9 more)

### Community 28 - "图片生成器"
Cohesion: 0.11
Nodes (13): get_image_generator(), ImageGenerator, OpenAIImageGenerator, _client_with(), generated_jpeg(), test_generate_asks_for_nothing_when_the_count_is_not_positive(), test_generate_decodes_the_returned_base64_image(), test_generate_never_sends_response_format() (+5 more)

### Community 29 - "智能体状态"
Cohesion: 0.11
Nodes (13): AccountConfig, JudgeScore, MaterialKind, Vertical, _account(), ExplodingLLM, _judging_state(), test_judge_hands_a_draft_to_a_human_when_scoring_is_unavailable() (+5 more)

### Community 30 - "草稿与评审节点"
Cohesion: 0.13
Nodes (14): node_draft(), node_judge(), _truncate_title(), PostLanguage, RecordingLLM, _state(), test_draft_asks_for_the_account_language_everywhere(), test_draft_falls_back_to_language_copy_when_the_headline_call_fails() (+6 more)

### Community 31 - "XHS 页面测试"
Cohesion: 0.13
Nodes (13): _draft(), _driver_with(), FakePage, test_publish_closes_browser_resources_before_playwright_manager_exits(), test_publish_maps_missing_upload_selector_to_page_changed(), test_publish_maps_post_click_timeout_to_unknown(), test_publish_maps_visible_failure_banner_to_rejection(), test_publish_preserves_primary_typed_error_when_cleanup_fails() (+5 more)

### Community 32 - "任务看板组件"
Cohesion: 0.14
Nodes (22): GRADIENTS, Props, abbrevId(), ACTIVE_COLUMNS, ALL_COLUMNS, BoardCard(), CardProps, JobsBoard() (+14 more)

### Community 33 - "前端开发依赖"
Cohesion: 0.07
Nodes (27): devDependencies, autoprefixer@^10.4.23, jsdom@^27.1.0, msw@^2.12.7, postcss@^8.5.6, tailwindcss@^3.4.19, @testing-library/jest-dom@^6.9.1, @testing-library/react@^16.3.2 (+19 more)

### Community 34 - "账号表单弹窗"
Cohesion: 0.11
Nodes (24): AccountFormModal(), close(), reset(), submit(), Field(), parseKeywords(), PLATFORMS, VERTICALS (+16 more)

### Community 35 - "Docker Compose 配置"
Cohesion: 0.09
Nodes (26): MINIO_ROOT_PASSWORD, MINIO_ROOT_USER, POSTGRES_DB, POSTGRES_PASSWORD, POSTGRES_USER, interval, retries, test (+18 more)

### Community 36 - "前端 UI 依赖"
Cohesion: 0.08
Nodes (24): @hookform/resolvers@^5.2.2, next-themes@^0.4.6, @radix-ui/react-alert-dialog@^1.1.15, @radix-ui/react-avatar@^1.1.11, @radix-ui/react-dialog@^1.1.15, @radix-ui/react-menubar@^1.1.16, @radix-ui/react-popover@^1.1.15, @radix-ui/react-progress@^1.1.8 (+16 more)

### Community 37 - "TSConfig App 配置"
Cohesion: 0.08
Nodes (23): compilerOptions, allowImportingTsExtensions, baseUrl, erasableSyntaxOnly, jsx, lib, module, moduleDetection (+15 more)

### Community 38 - "凭证 API 端点"
Cohesion: 0.13
Nodes (8): CredentialUpsertRequest, get_credentials(), _get_xhs_account(), get_xhs_login(), start_xhs_login(), upsert_credentials(), get_db(), LoginNotFoundError

### Community 39 - "数据库迁移脚本"
Cohesion: 0.13
Nodes (8): upgrade(), upgrade(), upgrade(), upgrade(), downgrade(), upgrade(), downgrade(), upgrade()

### Community 40 - "TSConfig Node 配置"
Cohesion: 0.10
Nodes (19): compilerOptions, allowImportingTsExtensions, erasableSyntaxOnly, lib, module, moduleDetection, moduleResolution, noEmit (+11 more)

### Community 41 - "资源清理与下载"
Cohesion: 0.16
Nodes (9): _cleanup(), _download_images(), _download_one_image(), _suffix_for_content_type(), _suffix_for_magic_bytes(), _write_store_image(), XhsAssetDownloadError, XhsPublishError (+1 more)

### Community 42 - "组件路径别名"
Cohesion: 0.11
Nodes (18): aliases, components, hooks, lib, ui, utils, iconLibrary, registries (+10 more)

### Community 43 - "XHS 图片收集与校验"
Cohesion: 0.13
Nodes (9): collect_images(), XhsDraftValidationError, FakeStore, test_collect_images_keeps_the_draft_image_order_when_mixing_sources(), test_collect_images_keeps_the_one_to_nine_image_boundary(), test_collect_images_maps_a_missing_stored_object_to_an_asset_error(), test_collect_images_rejects_a_stored_object_that_is_not_an_image(), test_download_images_rejects_invalid_count() (+1 more)

### Community 44 - "发布记录与适配器测试"
Cohesion: 0.14
Nodes (10): PublishRecordRow, test_api_loser_does_not_overwrite_winner_failed_status(), losing_publish(), test_api_loser_state_uses_winner_published_result(), losing_publish(), test_approval_does_not_insert_a_second_record_when_adapter_already_persisted(), test_conflict_safe_publish_record_reloads_the_concurrent_winner(), add_concurrent_winner() (+2 more)

### Community 45 - "SSRF 防护校验"
Cohesion: 0.25
Nodes (8): _host_key(), _is_allowed_url(), _is_loopback_literal(), _is_public_address(), _literal_address(), _resolve_and_pin_url(), _resolve_host(), _validate_urls()

### Community 46 - "账号创建请求校验"
Cohesion: 0.15
Nodes (3): AccountCreateRequest, AccountUpdateRequest, update_account()

### Community 47 - "DNS 固定传输层"
Cohesion: 0.14
Nodes (3): _PinnedHTTPTransport, _PinnedNetworkBackend, test_pinned_backend_connects_to_the_validated_address_without_new_dns_lookup()

### Community 48 - "ESLint 配置"
Cohesion: 0.15
Nodes (12): eslint@^9.39.1, @eslint/js@^9.39.1, eslint-plugin-react-hooks@^7.0.1, eslint-plugin-react-refresh@^0.4.24, globals@^16.5.0, typescript-eslint@^8.46.4, eslint, @eslint/js (+4 more)

### Community 49 - "配额环与评审摘要组件"
Cohesion: 0.22
Nodes (10): Props, QuotaRing(), Props, SummaryCard(), CountUp(), Props, StatCard(), toneStyles (+2 more)

### Community 50 - "XHS 页面驱动与错误"
Cohesion: 0.26
Nodes (3): XhsPageChangedError, XhsPublishRejectedError, PlaywrightXhsPageDriver

### Community 51 - "浏览器测试桩"
Cohesion: 0.18
Nodes (3): FakeBrowser, FakeContext, FakePlaywright

### Community 52 - "内容流水线构建"
Cohesion: 0.21
Nodes (5): build_pipeline(), _recover_state(), _route_after_judge(), node_revise(), PipelineState

### Community 53 - "账号配置"
Cohesion: 0.18
Nodes (10): accounts, cron, human_review, keywords, language, max_posts_per_day, name, platform (+2 more)

### Community 55 - "凭证加密"
Cohesion: 0.22
Nodes (3): test_cipher_rejects_unversioned_ciphertext(), test_cipher_round_trip_uses_versioned_ciphertext(), test_wrong_key_rejects_ciphertext()

### Community 56 - "Agent 文档"
Cohesion: 0.28
Nodes (9): Repository Guidelines (AGENTS.md), Domain Docs, docs/adr/ ADR 决策记录, GLOSSARY.md 领域词汇表, Issue Tracker: Local Markdown, 本地 Markdown 工单追踪器（.scratch/）, wayfinder map/child 工单操作, Triage Labels (+1 more)

### Community 57 - "主题聚焦清理"
Cohesion: 0.29
Nodes (3): _clean_subjects(), test_clean_subjects_keeps_only_bare_names(), test_every_vertical_ships_subject_copy()

### Community 60 - "Vite 配置"
Cohesion: 0.33
Nodes (4): plugin-inspect-react-code@^1.0.3, @vitejs/plugin-react@^5.1.1, plugin-inspect-react-code, @vitejs/plugin-react

### Community 61 - "NPM 脚本"
Cohesion: 0.33
Nodes (6): scripts, build, dev, lint, preview, test

### Community 62 - "TSConfig 根配置"
Cohesion: 0.33
Nodes (5): compilerOptions, baseUrl, paths, files, references

### Community 67 - "发布索引迁移"
Cohesion: 0.83
Nodes (3): downgrade(), _indexes(), upgrade()

## Knowledge Gaps
- **19 isolated node(s):** `omni-media-agent`, `discover（选题）`, `dedup（去重）`, `research（资料检索）`, `draft（初稿生成）` (+14 more)
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 759 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **42 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `JobStatus` connect `任务进度记录` to `模块初始化与基类`, `调度与 Worker 编排`, `API 主路由`, `数据模型 Schema`, `发布记录与适配器测试`, `LLM 客户端实现`, `内容流水线构建`, `API 集成测试`, `内容智能体节点`, `图片生成与收集`, `智能体状态`, `草稿与评审节点`?**
  _High betweenness centrality (0.030) - this node is a cross-community bridge._
- **Are the 45 inferred relationships involving `JobStatus` (e.g. with `_legacy_job_history()` and `list_jobs()`) actually correct?**
  _`JobStatus` has 45 INFERRED edges - model-reasoned connections that need verification._
- **What connects `omni-media-agent`, `discover（选题）`, `dedup（去重）` to the rest of the system?**
  _19 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `账号管理前端组件` be split into smaller, more focused modules?**
  _Cohesion score 0.057387057387057384 - nodes in this community are weakly interconnected._
- **Why does `Platform` connect `凭证仓储` to `模块初始化与基类`, `调度与 Worker 编排`, `账号登录服务`, `凭证 API 端点`, `API 主路由`, `账号仓储与端点`, `数据模型 Schema`, `发布记录与适配器测试`, `API 依赖注入`, `账号创建请求校验`, `任务进度记录`, `内容智能体节点`, `图片生成与收集`, `智能体状态`, `草稿与评审节点`?**
  _High betweenness centrality (0.025) - this node is a cross-community bridge._
- **Are the 41 inferred relationships involving `Platform` (e.g. with `_get_xhs_account()` and `AccountCreateRequest`) actually correct?**
  _`Platform` has 41 INFERRED edges - model-reasoned connections that need verification._
- **Should `XHS 发布者修复报告` be split into smaller, more focused modules?**
  _Cohesion score 0.0504828797190518 - nodes in this community are weakly interconnected._