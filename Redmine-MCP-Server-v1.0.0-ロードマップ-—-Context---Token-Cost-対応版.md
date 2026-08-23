## 基本方針

この MCP Server の主要目的の一つを、明示的に次のように定義します。

> **Redmine を生成AIから操作する際に、必要十分な情報だけを MCP 経由で提供し、コンテキストおよびトークン消費を抑える。**

したがって品質基準は、

```text
Correct
+
Secure
+
Context-efficient
```

の3つを同格として扱います。

単に正しい情報を返すだけでは不十分です。

例えば、

```text
redmine_list_issues
→ 正しい100件を返す
→ description / custom_fields まで全部含む
→ 数万 token
```

であれば、この MCP Server の目的上は設計不良とみなします。

基本構造：

```text
ADR / Tool Contract
        ↓
v0.0.1 Walking Skeleton
        [完了]
        ↓
v0.1.0 Read-only MCP
        [完了]
        ↓
v0.1.1 Read-only Contract Alignment
        ↓
v0.2.0 Metadata / Security /
       Context Cost Boundary
        ↓
v0.2.0 実装結果レビュー
        ↓
v0.3.0 Write Operations
        ↓
v0.4.0 Operational /
       Token Hardening
        ↓
v1.0.0 Stable Contract
```

**v0.2.0 完了後に、実装・CI・E2E・Context Budget の実測結果を基にロードマップを再評価します。**

v0.3.0 以降は現時点では方向性として扱います。

---

# 現在地点

## [[v0.0.1 — Walking Skeleton]]

完了。

実装済み：

```text
Docker PostgreSQL
Docker Redmine

Configuration Seed
Test Data Seed

MCP Read Only Role
mcp-test user
deterministic API Key

redmine_get_current_user

MCP stdio E2E
CircleCI
```

---

# [[v0.1.0 — Read‐only MCP]]

完了。

公開 Tool：

```text
redmine_get_current_user

redmine_get_issue
redmine_list_issues

redmine_get_project
redmine_list_projects

redmine_search
```

実装済み：

```text
RedmineClient

runtime response validation

RedmineNetworkError
RedmineHttpError
RedmineResponseError

MCP Error Mapping

Issue API
Project API
Search API

unit
integration
MCP E2E
```

実装結果から、以下の課題が判明しています。

```text
list が runtime 上で十分な summary ではない

list/search limit が ADR と不一致

422 errors が MCP 層で失われる

get_issue include が固定

allowed_statuses が通常取得されない

get_project の将来 envelope が未固定

MCP output naming が未固定

Node.js runtime 未 pin

ADR が repository に存在しない

cross-cutting test が各 Tool test に重複

E2E workflow が肥大化

Context Cost を測定する仕組みがない
```

Write 実装前にこれらを整理します。

---

# ADR

## ADR-001: MCP Transport

Transport：

```text
stdio
```

出力：

```text
stdout
→ MCP protocol only

stderr
→ diagnostic / audit
```

`src/**` では `console.log()` を原則禁止します。

ESLint により静的に防止します。

---

## ADR-002: Version Pinning

固定対象：

```text
Node.js
TypeScript
MCP TypeScript SDK
Zod

Redmine
PostgreSQL
```

以下で Node.js version を一致させます。

```text
local
CI
documentation
```

`package-lock.json` は Git 管理します。

---

## ADR-003: Tool Naming Policy

v1.0.0 の基本 Tool は9個とします。

```text
redmine_get_current_user

redmine_get_issue
redmine_list_issues
redmine_search

redmine_get_project
redmine_list_projects

redmine_create_issue
redmine_update_issue
redmine_add_issue_note
```

ただし v0.2.0 の実測結果によって、

```text
Tool 数
Tool description size
schema size
metadata discovery の往復数
```

を評価し、9 Tool 固定が本当に context-efficient か再検討します。

Tool 数を減らすこと自体を目的にはしません。

評価対象は、

```text
目的達成までの Tool calls
+
Tool definition context
+
Tool response context
```

の総量です。

---

## ADR-004: Tool Contract / Description Versioning

公開 Contract：

```text
Tool name
description

inputSchema
outputSchema

response semantics

annotations
availability rule
```

description も Contract とします。

変更：

```text
単なる表現改善
→ editorial

Tool 選択
precondition
side effect
retry
security semantics

の変更
→ semantic contract change
```

v1.0.0 以降は semantic contract change を安易な patch release で行いません。

`tools/list` snapshot によって変更をレビュー可能にします。

---

# ADR-005: Context Budget / Token Cost

今回の更新で重要度を引き上げます。

Context Budget は Hardening 項目ではなく、**MCP Server の基本機能要件**です。

## Projection 原則

```text
list
→ bounded summary

get
→ bounded detail

optional heavy data
→ explicit include
```

TypeScript の `Omit<>` だけでは projection とみなしません。

実際に serialized response から不要 field が除外されていることを検証します。

---

## Issue List

```text
redmine_list_issues

default: 10
max:     20
```

summary：

```text
id
subject

project
tracker
status
priority

assigned_to
fixed_version

updated_on
```

原則返さない：

```text
description
journals
relations
attachments
large custom field values
```

---

## Search

```text
default: 10
max:     20
```

summary：

```text
id
title
type
url
snippet
datetime
```

`snippet` は長さを制限します。

---

## Project List

summary：

```text
id
identifier
name
parent_id
```

候補：

```text
default: 50
max:     100
```

最終値は Context Budget の実測で決めます。

---

## 3種類の計測値

Context Cost は以下の3層に分けます。

### 1. Serialized Bytes

```text
JSON.stringify(response)
↓
UTF-8 byte length
```

これは deterministic なので、

```text
CI hard gate
```

として使用します。

### 2. Reference Tokens

基準 tokenizer を1つ決め、

```text
serialized JSON
↓
reference tokenizer
↓
estimated tokens
```

を計測します。

これは、

```text
optimization metric
```

として使用します。

model/tokenizer の変更で数値が変わり得るため、原則として唯一の hard gate にはしません。

### 3. Actual Model Usage

実 LLM / MCP Client が usage 情報を取得できる場合に、

```text
input tokens
output tokens
total tokens
```

を記録します。

これは deterministic CI ではなく、

```text
usability / end-to-end evaluation
```

で使用します。

---

## 測定対象

### Tool Discovery Cost

```text
tools/list
```

対象：

```text
Tool name
description
inputSchema
outputSchema
annotations
```

### Tool Response Cost

```text
list_issues default/max

search default/max

list_projects default/max

get_issue core

get_issue + allowed_statuses

get_issue + journals

get_project core

get_project + metadata
```

### Workflow Cost

単独 Tool だけでなく、

```text
目的達成までの合計
```

も測定します。

例：

```text
Issue discovery

search
↓
get_issue
```

```text
Project discovery

list_projects
↓
get_project
```

将来：

```text
Issue creation

get_project
↓
create_issue
```

評価値：

```text
Tool call count
total response bytes
reference token total
```

---

## Context Budget 文書

```text
docs/context-budget.md
```

に baseline と threshold を記録します。

例：

| Scenario | Byte Budget | Reference Token |
|---|---:|---:|
| `tools/list` | CIで決定 | reference |
| `list_issues(10)` | CIで決定 | reference |
| `list_issues(20)` | CIで決定 | reference |
| `search(10)` | CIで決定 | reference |
| `get_issue` | CIで決定 | reference |
| `get_issue+journals` | CIで決定 | reference |
| `get_project` | CIで決定 | reference |

具体値は実測してから固定します。

現時点で恣意的な token threshold は設定しません。

---

# ADR-006: Test Configuration / Test Data

Configuration：

```text
Settings

Trackers
Issue Statuses
Roles

WorkflowTransition
WorkflowPermission

Custom Fields
Enumerations
```

Test Data：

```text
Users
Projects
Versions
Memberships

Issues
Journals
Relations
```

件数目標は設けません。

```text
scenario
↓
fixture
```

による scenario-driven fixture とします。

Context Budget 用 fixture についても deterministic にします。

---

# ADR-007: Permission Model

安全境界：

```text
1. Redmine Role / Membership
2. MCP Write Guard
3. Tool-side deterministic validation
4. Tool Schema
5. Tool Description
6. Tool annotations
```

Read-only と Writer を分離します。

```text
MCP Read Only
mcp-test

MCP Writer
mcp-writer
```

---

# ADR-008: Distribution

基本：

```text
git clone
↓
npm ci
↓
npm run build
↓
node dist/src/index.js
```

npm publish / Docker image publish は v1.0.0 必須条件にしません。

---

# ADR-009: MCP Output Contract

v0.2.0 までに、

```text
inputSchema
outputSchema
structuredContent
```

を Contract 化します。

必要なら互換性のため、

```text
structuredContent
+
content text
```

を併用します。

外部 MCP JSON：

```text
snake_case
```

TypeScript：

```text
camelCase
```

で統一します。

---

# ADR-010: Local Development Lifecycle

維持します。

```bash
npm run redmine:start
npm run redmine:seed
npm run redmine:reset
npm run redmine:stop
```

---

# [[v0.1.1 — Read‐only Contract Alignment]]

次の実作業です。

---

# Phase 15: Summary Projection / Pagination

最優先です。

```text
normalizeIssueDetail()
normalizeIssueSummary()

normalizeProjectDetail()
normalizeProjectSummary()
```

を分離します。

`redmine_list_issues`：

```text
default = 10
max = 20
```

`redmine_search`：

```text
default = 10
max = 20
```

テスト：

```text
description が存在しない
journals が存在しない
relations が存在しない
```

### Subject filter

MCP contract：

```text
subject
→ substring search
```

Redmine 固有 operator は Client 層で処理します。

テスト：

```text
exact
partial
no match
```

---

# Phase 15-A: Context Measurement Foundation

ここで最初の Context Cost 対応を入れます。

まだ tokenizer は必須ではありません。

共通 helper：

```text
serialize MCP result
↓
UTF-8 byte count
```

を実装します。

測定対象：

```text
tools/list

list_issues default
search default

get_issue core
get_project core
```

この段階では、

```text
baseline recording
```

を主目的とします。

まだ厳しい threshold は設定しません。

---

# Phase 15-B: Read-only Contract Regression Baseline

実施：

```text
tools/list contract snapshot

list projection invariant

test naming cleanup

duplicated assertion cleanup

no-console enforcement
```

snapshot：

```text
name
description
inputSchema
```

後に、

```text
outputSchema
annotations
```

も追加します。

この段階では大規模 registry refactor は行いません。

---

# Phase 16: 422 Validation Error Preservation

422：

```json
{
  "code": "validation_error",
  "status": 422,
  "message": "Redmine rejected the request.",
  "errors": [
    "Status is invalid"
  ]
}
```

とします。

返さない：

```text
raw body
stack
API key
Authorization
```

`errors` は件数・文字数を制限します。

---

# Phase 17: `redmine_get_issue` Include Contract

固定 include を廃止します。

入力：

```text
issue_id

include:
  journals
  relations
  children
  attachments
  allowed_statuses
```

基本：

```text
get_issue
→ core detail
```

必要な場合だけ、

```text
+journals
+relations
+allowed_statuses
```

とします。

同時に byte size を個別計測します。

特に、

```text
core
vs
core + journals
```

の差を baseline 化します。

---

# Phase 18: `redmine_get_project` Stable Envelope

固定：

```json
{
  "project": {},
  "trackers": [],
  "categories": [],
  "custom_fields": [],
  "versions": null,
  "members": null,
  "priorities": null,
  "warnings": []
}
```

意味：

```text
null
→ not requested / not loaded

[]
→ requested successfully / zero results
```

---

# Phase 19: ADR / Contract Synchronization

`docs/adr/` を source of truth にします。

```text
ADR-001
...
ADR-010
```

優先：

```text
ADR
↓
Contract Test
↓
Implementation
```

---

# Phase 20: Node.js Runtime Pin

以下を統一：

```text
local
CircleCI
documentation
```

CircleCI image に偶然入っている Node version へ依存しません。

---

# Phase 21: Read-only Regression

確認：

```text
tools/list

list → summary
search → get
list → get

subject substring search

optional include

allowed_statuses

422 mapping

API key leak
stdout contamination

response byte baseline
```

## v0.1.1 Acceptance Criteria

- runtime summary projection
- `list_issues default=10 / max=20`
- `search default=10 / max=20`
- subject semantics 固定
- 422 `errors[]`
- optional include
- allowed statuses
- Project envelope
- external JSON snake_case
- ADR repository 化
- Node.js pin
- `tools/list` snapshot
- no-console guard
- response byte measurement helper
- deterministic baseline measurement
- unit / integration / E2E 成功

---

# v0.2.0 — Metadata / Security / Context Cost Boundary

v0.2.0 は Write の準備だけでなく、**Context Cost を設計上の制約として固定するリリース**とします。

---

# Phase 22: Project Metadata Aggregation

`redmine_get_project`：

```text
Project
+
Versions
+
Memberships
+
Priorities
```

返却：

```text
project
trackers
categories
custom_fields
versions
members
priorities
warnings
```

Write 用 ID discovery を成立させます。

同時に、

```text
core project
vs
full metadata
```

のサイズ差を測定します。

---

# Phase 23: Partial Failure

Core failure：

```text
Tool failure
```

Optional metadata failure：

```text
partial result
+
warnings
```

warnings 自体も bounded にします。

---

# Phase 24: Structured Output

Read-only Tool に、

```text
outputSchema
structuredContent
```

を追加します。

Contract：

```text
handler result
↓
outputSchema validation
```

structured output 導入後、

```text
content text との二重化による context 増加
```

も測定します。

必要以上に同じデータを二重保持しない方針を決定します。

---

# Phase 25: Tool Annotations

Read-only：

```text
readOnlyHint: true
destructiveHint: false
```

Write：

```text
readOnlyHint: false
```

Create / Note：

```text
idempotentHint: false
```

---

# Phase 26: Separate Writer Role / User

```text
MCP Read Only
MCP Writer
```

を分離します。

Writer：

```text
View projects
View issues
Add issues
Edit issues
Add notes
```

与えない：

```text
Delete issues
Manage projects
Manage members
Manage custom fields
```

---

# Phase 27: Write Guard

デフォルト：

```text
REDMINE_WRITE_ENABLED=false
```

false の場合：

```text
create
update
add_note
```

を `tools/list` に出しません。

これは安全性だけでなく、

```text
不要な Write Tool definition を
LLM context に載せない
```

という Context Cost 上の効果も測定します。

測定：

```text
tools/list
Read-only mode

vs

tools/list
Write enabled
```

---

# Phase 28: Test Architecture Consolidation

v0.3.0 に進む前の必須 Phase。

## Tool Registry

```text
ALL_TOOLS
READ_ONLY_TOOLS
WRITE_TOOLS
LIST_TOOLS
```

各 definition：

```text
name
description

inputSchema
outputSchema

annotations

handler
availability
```

構造：

```text
Tool Registry
   ├─ MCP registration
   ├─ contract tests
   ├─ invariant tests
   ├─ security tests
   └─ context budget tests
```

---

## Registry-driven Invariants

```text
ALL_TOOLS
→ error contract
→ secret leakage
→ schema validation

READ_ONLY_TOOLS
→ annotation validation

WRITE_TOOLS
→ Write Guard

LIST_TOOLS
→ summary projection
→ context budget
```

Tool 追加時に横断 test をコピーしません。

---

## E2E 再編

候補：

```text
tests/e2e/
├── tool-smoke.test.ts
├── read-only-workflows.test.ts
└── security.test.ts
```

Write 後：

```text
write-workflows.test.ts
```

を追加します。

---

## E2E Parallelism

初期：

```text
fileParallelism = false
```

Write E2E を deterministic にします。

---

# Phase 29: Context Budget / Token Cost Baseline

ここが v0.2.0 の重要 Phase です。

## Measurement Pipeline

```text
deterministic seed
↓
MCP Client
↓
tools/list / tools/call
↓
serialize
↓
bytes
↓
reference tokenizer
↓
estimated tokens
↓
baseline comparison
```

---

## Tool Discovery Measurement

測定：

```text
tools/list
```

記録：

```text
Tool count
serialized bytes
reference tokens
```

これにより、

```text
description が長すぎる
schema が巨大
Tool 数が多すぎる
```

などを検出します。

---

## Tool Response Measurement

最低限：

```text
list_issues(10)
list_issues(20)

search(10)
search(20)

list_projects(default/max)

get_issue(core)

get_issue(+allowed_statuses)

get_issue(+journals)

get_project(core)

get_project(full metadata)
```

---

## Workflow Measurement

Read-only の代表 workflow：

### Issue Search

```text
search
↓
get_issue
```

### Issue List

```text
list_issues
↓
get_issue
```

### Project Discovery

```text
list_projects
↓
get_project
```

記録：

```text
Tool call count

response bytes total

reference tokens total
```

---

## Baseline Artifact

例えば：

```text
docs/context-budget.md
```

に、

| Scenario | Calls | Bytes | Reference tokens | Budget |
|---|---:|---:|---:|---:|
| `tools/list` | 1 | measured | measured | fixed |
| `list_issues(10)` | 1 | measured | measured | fixed |
| `search → get_issue` | 2 | measured | measured | fixed |
| `list_projects → get_project` | 2 | measured | measured | fixed |

を記録します。

---

## CI Policy

### Hard Gate

```text
serialized bytes
```

### Reference Metric

```text
estimated tokens
```

### Review Metric

```text
workflow call count
```

とします。

単に token 数だけで CI failure にしません。

---

# v0.2.0 Acceptance Criteria

## Contract

- Read-only contract 固定
- outputSchema
- structuredContent
- annotations
- Project metadata aggregation
- partial failure

## Security

- Read Only / Writer 分離
- Write Guard
- Write disabled 時に Write Tool 非公開

## Test Architecture

- Tool Registry が source of truth
- registry-driven registration
- table-driven invariants
- E2E 再編
- E2E parallelism policy 固定

## Context / Token Cost

- `tools/list` byte/token baseline
- 各 Read-only Tool response baseline
- heavy include 個別 baseline
- representative workflow baseline
- `docs/context-budget.md`
- deterministic byte thresholds
- reference tokenizer 導入
- context budget regression test
- Write disabled による `tools/list` 削減量を計測

---

# v0.2.0 完了後 — ロードマップ再評価

ここで一度止めます。

実装結果を見て、

```text
repository
CI
E2E
Tool Registry
Context Budget
reference token measurements
```

を再評価します。

特に次を判断します。

### Tool 数

```text
9 Tool のままでよいか
```

ではなく、

```text
9 Tool にした結果
tools/list は何 token か

目的達成まで何 call 必要か
```

で判断します。

### Metadata Discovery

```text
get_project 1回
```

で十分か、

別 Tool の方が総 context を減らせるかを実測します。

### Structured Output

`structuredContent` と `content text` の併用が context を二重消費していないか確認します。

### Write Contract

ID ベースが本当に最小コストか、

```text
name → server side resolution
```

の方が Tool calls を減らせるか検討します。

ここで **v0.3.0〜v1.0.0 のロードマップを再作成します。**

---

# v0.3.0 — Write Operations

以下は現時点では方向性です。

---

# Phase 30: RedmineClient Write Transport

追加：

```text
createIssue()
updateIssue()
addIssueNote()
```

domain-oriented Client を維持します。

---

# Phase 31: `redmine_create_issue`

想定入力：

```text
project_id
tracker_id
subject
description
priority_id
assigned_to_id
fixed_version_id
category_id
parent_issue_id
custom_fields
```

ただし v0.2.0 の Context Cost 評価結果により、

```text
ID input
vs
name input + server-side resolution
```

を再検討します。

---

# Phase 32: `redmine_update_issue`

Status update：

```text
requested status
↓
GET issue + allowed_statuses
↓
deterministic validation
↓
PUT
```

---

# Phase 33: `redmine_add_issue_note`

Note を attribute update から分離します。

---

# Phase 34: Retry / Idempotency

```text
GET
→ retryable

Create
→ no automatic retry

Add Note
→ no automatic retry
```

ambiguous failure：

```text
write_result_unknown
```

として扱います。

---

# Phase 35: Write Workflow Context Cost

Write E2E に Context Cost を追加します。

### Create

```text
get_project
↓
create_issue
```

### Status Update

```text
get_issue + allowed_statuses
↓
update_issue
```

### Note

```text
get_issue
↓
add_issue_note
```

記録：

```text
Tool call count
response bytes
estimated tokens
```

Write Tool 自体が小さくても、

```text
前処理として4 Tool必要
```

なら設計を再検討します。

---

# Phase 36: Write Audit / E2E

Read-only user と Writer を分離して検証します。

---

# v0.4.0 — Operational / Token Hardening

方向性。

---

# Phase 37: CircleCI Release Hardening

```text
npm ci
↓
format
↓
lint
↓
typecheck
↓
unit
↓
build
↓
Redmine reset
↓
integration
↓
MCP E2E
↓
context budget
```

---

# Phase 38: Audit Logging Hardening

記録：

```text
timestamp
correlation_id
tool
project_id
issue_id
changed_fields
result
duration
```

秘密情報・全文本文は記録しません。

---

# Phase 39: Redmine Compatibility

Primary Redmine version と次期 Redmine version を検証します。

---

# Phase 40: Production Configuration Parity

本番制約と test configuration の差分を検出可能にします。

---

# Phase 41: Final Context Budget

v1.0.0 候補で再計測します。

```text
9 Tool tools/list

Read-only responses

Write responses

Read-only workflows

Write workflows
```

baseline からの増減をレビューします。

---

# Phase 42: Actual Token Usage / LLM Regression

ここで初めて実 LLM を使用した token 評価を行います。

MCP Client / API が usage を提供できる場合：

```text
model
model version

input tokens
output tokens
total tokens

Tool calls
```

を記録します。

代表 scenario：

```text
Issue search
Project discovery
Issue create
Issue update
Add note
```

可能であれば比較：

```text
MCP optimized flow

vs

大量の Redmine data を直接 context に与える flow
```

これによって、

> MCP Server を作ったことで実際に token 消費をどれだけ削減できたか

を評価します。

これはモデル依存なので通常 CI の hard gate にはしません。

---

# Phase 43: Usability Regression

評価：

```text
Tool selection
Tool call count
unnecessary calls
ID discovery
retry behavior
context consumption
```

Context Cost と usability を同時に確認します。

---

# Phase 44: Release Documentation

完成：

```text
README.md
CHANGELOG.md

docs/adr/
docs/context-budget.md

installation
configuration
permissions
security model

Tool contract
retry policy

supported Redmine versions

test architecture

Context / Token Cost policy
```

---

# v1.0.0 Acceptance Criteria

## Correctness

- Read-only / Write Tool が仕様どおり動作
- runtime validation
- deterministic error mapping
- partial failure
- status transition guard

## Security

- Read Only / Writer 分離
- Write Guard
- Role / Membership による最終 authorization
- secret leakage なし
- stdout contamination なし
- non-idempotent Write 自動 retry なし

## MCP Contract

- Tool names 固定
- inputSchema 固定
- outputSchema 固定
- structuredContent
- descriptions 固定
- annotations 固定
- external JSON snake_case

## Test Architecture

- Tool Registry single source of truth
- registry-driven Tool registration
- table-driven invariant tests
- Tool 固有 test と横断 test 分離
- deterministic E2E
- Write Guard regression
- Context Budget regression

## Context Efficiency

- list = bounded summary
- get = bounded detail
- heavy field = optional include
- list/search pagination 固定
- `tools/list` budget 固定
- Tool response budget 固定
- Workflow budget 固定
- byte size CI gate
- reference token baseline
- actual token regression suite
- unnecessary Tool call を測定可能

## CI

```text
format
lint
typecheck
unit
build
integration
MCP E2E
context budget
```

LLM API は deterministic CI の必須条件にしません。

---

# リリースロードマップ

| Version | 状態 / 目的 | 主な内容 |
|---|---|---|
| **v0.0.1** | **完了** / Walking Skeleton | Docker、Seed、専用 User/Role、Current User、MCP E2E |
| **v0.1.0** | **完了** / Read-only | 6 Read-only Tools、Client、Error Model、unit/integration/E2E |
| **v0.1.1** | **次の作業** / Contract Alignment | Summary projection、pagination、422、optional include、Project envelope、ADR、Node pin、**byte measurement foundation** |
| **v0.2.0** | Metadata / Security / Context Boundary | Metadata aggregation、partial failure、structured output、annotations、Writer、Write Guard、Tool Registry、test architecture、**Context Budget / reference token baseline** |
| **再評価** | **重要ゲート** | Tool 数、metadata discovery、schema/description size、workflow cost、Write contract を実測して再設計 |
| **v0.3.0** | Write | Create、Update、Note、retry policy、Write E2E、**Write workflow context cost** |
| **v0.4.0** | Hardening | CI、Audit、Redmine compatibility、final Context Budget、**actual LLM token regression** |
| **v1.0.0** | Stable Contract | Correct / Secure / Context-efficient の3条件を満たした公開 Contract を固定 |

## 当面の実装順序

現在はここまでを具体的な作業範囲として固定するのが適切です。

```text
Phase 15
Summary Projection / Pagination
        ↓
Phase 15-A
Context Measurement Foundation
        ↓
Phase 15-B
Contract Regression Baseline
        ↓
Phase 16
422 Error Preservation
        ↓
Phase 17
Optional Include / allowed_statuses
        ↓
Phase 18
Project Stable Envelope
        ↓
Phase 19–21
ADR / Node Pin / Read-only Regression
        ↓
v0.1.1
        ↓
Phase 22–29
v0.2.0
        ↓
Context / Token Cost を含めて全面レビュー
```

今回の変更で特に重要なのは、**「トークン計測」を v0.4.0 の性能確認として後付けするのではなく、v0.1.1 から計測基盤を作り、v0.2.0 で予算を Contract 化する**点です。

このプロジェクトでは最終的に、

```text
正しい結果を返す
```

だけでなく、

```text
正しい結果を
必要最小限の情報量と
必要最小限の Tool call 数で返す
```

ことを v1.0.0 の完成条件にするのが適切です。
