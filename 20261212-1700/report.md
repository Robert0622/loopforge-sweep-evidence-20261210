# Robert0622 定时 CR 报告（2026-12-12 17:00）

- 比对基线：`files/cr-robert0622-1212-1600/status.json`（91 个 open PR）
- 当前 Robert0622 open PR：92 个。仅新增 #2080；其余 91 个 head、updated_at 与基线完全一致，无新评论、无关闭/合并，按规则跳过。
- 本轮处理：#2080（新增）做 CR + 私有环境部署实测 + 修复 CI。

## #2080 fix(web): 英文界面平台内置共享规则名仍显示中文

- PR：https://github.com/Tencent/LoopForge/pull/2080
- 初始 head：`06a977b1`；最终 head：`00a9edd2`（含本轮 CI 修复 `a0f8c51` 与仓库自动化补入的 Go 1.26.12 依赖提交）
- 改动：`web/app.js` 新增 `catalogRuleDisplayName`，`web/app/assets.js` 规则卡片显示名、`web/app/flows.js` 角色编辑器规则列复用它；仅当 `id=public-engineering` 且名称为「工程与验证约束」时按英文显示，项目副本/用户改名保持原文；新增 webtest。

### CR 结论

- 逻辑正确：匹配条件同时限定平台规则 id 与内置中文名，项目副本 id 带项目后缀（`availableGenericRuleID` → `<id>-<project>`），不会误翻。
- 影响面覆盖：能力资产规则卡片、规则详情标题、规则搜索、角色编辑器规则列表均走同一显示函数；`assetMatchesQuery` 同时保留原文匹配，英文界面仍可搜中文名。
- 发现并修复真实 CI 缺陷：`web/assets_detail_test.js` 单独 eval `web/app/assets.js`（不加载 app.js），新代码调用 app.js 里的 `catalogRuleDisplayName` 抛 `ReferenceError: catalogRuleDisplayName is not defined`，导致 `go test ./web` 的 `TestAssetDetailBehaviour` 失败（GitHub actions `core` 同样失败）。修法：把 helper 移到 `assets.js`（显示名逻辑与使用处同文件），app.js 不再声明；flows.js 在运行时调用，脚本加载顺序不受影响。

### 修复后验证

- `go test ./web/...`：`agentflow/web` 13.9s ok、`agentflow/web/previewui` ok（含原失败的 `TestAssetDetailBehaviour`）。
- `webtest/tests/i18n-english-surface.test.mjs`：36/36；`npm test` 全量 736 用例：735 通过 / 1 跳过 / 0 失败（退出码 0）。
- 私有环境部署实测（真实 MariaDB 11.8.9 + 最终 head 构建的二进制 + Chromium 156，web 资源随构建嵌入）：22/22 场景通过，0 个未捕获 JS 错误。

### 实测场景（截图在 `shots/`）

英文界面：
1. 能力资产 · 规则 · 共享：`public-engineering` 卡片标题为 “Engineering and verification rules”，卡片内无中文规则名，id 仍为 public-engineering。
2. 规则搜索 “Engineering and verification” 命中平台规则。
3. 规则详情页标题为英文，无中文。
4. 项目内同名副本 `public-engineering-copy` 仍显示保存的中文名（不被翻译）。
5. 共享沙箱 `generic-docker` 仍显示 “Docker sandbox”（原有翻译无回归）。
6. 角色编辑器「技能与工具」：平台规则显示英文且保持勾选；项目副本显示中文。
7. 角色编辑器规则过滤：英文词命中平台规则；中文「工程」只命中中文项目副本。
8. 引用项目副本的角色，在英文界面同样显示副本保存的中文名。

中文界面：
9. 共享规则仍显示「工程与验证约束」，无英文混入。
10. 角色编辑器规则仍显示中文。

接口/数据层：
11. `/api/rules` 平台规则名称仍为「工程与验证约束」——仅显示层翻译，不改写数据。

### CI

- 初始 head `06a977b1` 的 `core` 失败即上述 `catalogRuleDisplayName is not defined`（`actions/runs/48955045807`），非环境问题；修复提交 `a0f8c51` 后本地 `go test ./web` 通过。
- 最终 head `00a9edd2`：18/18 项 CI 全部成功（core、webtest、browser、Build linux amd64/arm64、e2e-required、platform-required 等）。

### 评论与审批

- 修复提交：`a0f8c51` 已推送到 `Tencent:LoopForge/fix/i18n-platform-rule-name`，PR 已更新，MERGEABLE。
- 实测与 CR 评论：https://github.com/Tencent/LoopForge/pull/2080#issuecomment-7649118779（含 5 张截图，证据仓 `20261212-1700/`）。
- 当前 GitHub token 属于 PR 作者 Robert0622，GitHub 拒绝作者自批（`Review Can not approve your own pull request`），mergeStateStatus 仍为 BLOCKED / REVIEW_REQUIRED；需维护者 Approve 后即可合入，代码与 CI 侧已无待办。