# PROJECT BOOTSTRAP template

このprojectでAI開発を開始・再開する時の固定入口。

## Common SAHOU

- Repository: `shgeta/ai-development-sahou`
- Ref: `main`
- Load mode: `routed`
- Routing index: `specs/README_共通仕様セット.md`
- Cache mode: `shared exact-SHA snapshot`
- Shared cache role: read optimization only
- Authority: GitHub repository ref / exact commit / tree

### Startup rule collector（任意、Adapter 読込前）

- Collector: `<repository + ref/pin + path or registered tool identity; N/A if none>`
- Invocation / export: `<exact command or callable contract>`
- Runtime / read authorization: `<required runtime, CLI authentication, connector alternatives>`
- Input / output / completeness: `<scope, result format, revision, missing/review status>`

作法一括取得は repository 全体の ZIP 取得とは別の操作。定義済み collector を先に解決し、repository script なら exact ref から取得して検査し実行する。MCP tool 一覧にスクリプト名がないことを実装不存在と扱わない。認証済み CLI が利用不能でも exported read callbacks があれば認可済み connector に接続する（例: `loadBootstrap({resolve, file, issue, comments})` は ref→SHA・exact-ref file・Issue・全コメントページの読み取りに対応）。取得結果は読了ではなく、必読範囲と revision、未取得・変更検知を照合する。未定義／実行不能時は snapshot 経路または exact-ref 部分取得へ移る。詳細は共通 README の Startup rule collector 節。

### Repository snapshot の起動手順（Adapter 読込前）

この節は共通 SAHOU README の起動手順を持ち運ぶための要約であり、独立した取得仕様ではない。共通仕様の revision が解決できた後は当該 revision の規則を使用する。

対象 repository と ref（明示 pin を含む）を確認し、exact commit SHA / Git tree SHA を解決する。次を上から適用し、成功した完全取得経路で止める。

1. 同一 repository / commit の検証済み snapshot があれば再利用する。
2. 既存の認可済み Actions artifact を検索する。GitHub API の `GET /repos/{owner}/{repo}/actions/artifacts`（ページ送りも確認）または同等の一覧操作で、対象 SHA の snapshot を探す。未失効で対象 repository・revision に一致する artifact の ID を選び、`download_workflow_artifact(repo_full_name, artifact_id)` 相当の ZIP 一括取得操作で回収する。返された file reference を現在の実行環境で読み込み、展開・検証する。共通 SAHOU 自身では `sahou-exact-snapshot-{commit SHA}` が既存 workflow の artifact 名である。
3. 既存 snapshot を取得・検証できなければ、認可された Git clone / archive で対象 exact commit を直接取得する。
4. 直接取得不能なら、対象 repository が定義した認可済み snapshot workflow を対象 revision で起動し、完了後に 2 の回収を行う。起動機能がなければ既存の snapshot-request 経路を確認する。利用できない workflow や request 経路を推測で作成・実行しない。書込みを伴う操作は別途適用される認可・作業規則に従う。
5. 一括取得が不可能な場合だけ exact-ref 部分取得と SEARCH + closure に移る。失敗した同一条件を反復しない。

ZIP の取得成功だけでは完了ではない。repository identity、対象 commit/tree、archive/manifest のハッシュ、展開後の全 tracked file と tree manifest・file hashes の対応を検証する。安全に展開できない archive、欠損、revision 不一致、未取得の範囲は完全取得と認定しない。file reference を実際に読み取れない環境も未取得とする。認可・機密境界を維持し、署名付き URL や認証情報を記録しない。詳細は routing index §2.0a と GitHub Adapter に従う。全 snapshot を会話 context へ展開せず必要作法だけを load する。

### Startup rule

0. 正本Bootstrapにcollectorの記載がある場合は上記の手順で先に取得し、利用可能な取得結果を再利用する。
1. `shgeta/ai-development-sahou` のtarget refからexact commit SHAを確認する。
2. 上記のRepository snapshot起動手順に従い、shared cacheの同一SHA snapshotをresolveし、integrityを確認する。miss時だけexact repository snapshotを取得・更新する。collector取得結果が完全snapshotではないことを明示し、必要な取得範囲を照合する。
3. routing indexを読み、Common SAHOUをbaselineとして必要moduleを特定する。
4. このBootstrapからProject Localの有無とcurrent locationをresolveする。
5. Project Localが存在する場合は、index / applicable explicit override / mapping / extension / required Adapter referenceだけを読む。
6. Common SAHOUへProject Localのexplicit overlayを適用し、このprojectのEffective SAHOUを構成する。Project LocalがN/Aなら Common SAHOU をそのままEffective SAHOUとする。
7. 以後のrouting、Adapter解決、folder/path解決、authority解決はEffective SAHOUに従う。
8. project固有authority、Current State、Open Work Item、actual taskを確認する。
9. すべての案件で共通必読module `specs/core/WHEN_IN_DOUBT_v1.0.md` と Required SAHOU modulesをloadする。
10. task triggerに一致するConditional modulesだけをloadする。
11. 個別作法を適用する場合は、初期適用・途中適用ともにrouting index §2.0に従い、正本Bootstrapと指定必読規則を先にloadする。その後、selected moduleの明示dependency closureだけを追加loadする。
12. cache snapshot全体やProject Local全体をconversation contextへ展開しない。
13. 作業中に新しいtriggerが発生した時だけ追加moduleをloadする。
14. `SAHOU_FULL.md` 等の派生full bundleをauthorityとして使用しない。

## SAHOU Project Local

Project Localを使わないprojectは `N/A` とする。

- Project Local: `<path or persistent reference or N/A>`
- Project Local mode: `embedded | sidecar | N/A`
- Project Local index: `<reference or N/A>`
- Effective SAHOU: `Common only | Common + Project Local overlay`
- Task Staging Adapter: `<adapter reference or N/A>`
- Task Staging Certification: `<certification reference or N/A>`

Project Localの `Local` はmachine-local temporary workspaceを意味しない。Common override、project固有AISPEC、physical/logical mapping、environment-specific Adapter、certification等のproject-scoped layerとして扱う。

Commonはbaselineであり、Project Localのexplicit override / mapping / extensionをoverlayした結果をこのprojectのEffective SAHOUとする。implicit overrideは適用しない。

durable outputを持つscheduled / unattended production taskでは、まずvalid certification付きTask Staging Adapterを確認し、存在すればそれを優先する。存在しない / expired / invalid / REVALIDATEでも、それだけを理由にtaskを停止しない。product/environment Adapterがdefault noncanonical fallbackを定義し、current runtimeでwrite可能ならその経路へ `DEFAULT_FALLBACK_SAVED` として退避する。fallbackも利用できない場合は他のeligible noncanonical候補を探索し、canonical authorityへ自動fallbackしない。separate scheduled Test Taskによるacceptanceとcertificationは別途進め、READY後の実行からcertified Adapterを優先する。

## SAHOU modules

### Required for all work

- `specs/core/WHEN_IN_DOUBT_v1.0.md`

### Required for GitHub work

- `specs/github/GITHUB_AI作業運用共通仕様_v1.19.md`

### Conditional

projectで使うものだけ残す / 追加する。

- AISPEC semantic work:
  - `specs/aispec/AISPEC_AI仕様記述共通仕様_v1.2.md`
- Project Local:
  - `specs/platform/SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md`
- scheduled / unattended task staging:
  - `specs/platform/TASK_STAGING_STORE_AISPEC_v1.2.md`
  - `specs/platform/SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md`
  - product Adapterのdefault fallback mapping
  - projectのTask Staging Adapter / certification（存在する場合）
- durable log:
  - `specs/log/LOG_CORE_v1.0.md`
- Decision Journal (adopted projects only):
  - `specs/log/LOG_CORE_v1.0.md`
  - `specs/log/DECISION_JOURNAL_PLUGIN_v0.1.md`
  - conflict時: `specs/log/DECISION_CONFLICT_RESOLUTION_v0.1.md`
  - snapshot/replay時: `specs/log/DECISION_SNAPSHOT_v0.1.md`
- production Web update log:
  - `specs/log/LOG_CORE_v1.0.md`
  - `specs/web/WEB_UPDATE_LOG_PLUGIN_v1.0.md`
- Safe Commit trigger:
  - `specs/safe-commit/GITHUB_SAFE_COMMIT_ENGINE_AISPEC_v1.2.md`
  - 実操作時のみ `specs/safe-commit/GITHUB_SAFE_COMMIT_ENGINE_REFERENCE_v1.1.md`
- Research:
  - `specs/research-evidence/RESEARCH_CORE_v0.1.md`
  - `specs/research-evidence/RESEARCH_EVIDENCE_CORE_SCHEMA_v0.1.md`
  - taskに必要なpluginのみ
- Chemical research:
  - `specs/research-evidence/plugins/chemical/CHEMICAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md`
- Raw-material research:
  - `specs/research-evidence/plugins/chemical/RAW_MATERIAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md`
  - parent dependencyとして Chemical Research Plugin もloadする
- Product adapter:
  - product固有mappingが必要な時だけ対応Adapter

## Project identity

- Repository: `<owner>/<repo>`
- Project slug: `<stable slug for misc-hosted or repository-less project, otherwise N/A>`
- Logical project root: `<GitHub work spec §4.5 logical root>`
- Default branch: `<branch>`
- Project spec: `<path or reference>`
- Persistent Project Store: `<adapter + stable project root locator or N/A; Spaceの場合はverified Space ID / root Page ID / observed display name>`
- Current State: `<persistent-store reference>`
- Reusable snapshot: `<repository-level exact-byte store locator / workflow or N/A; misc内の個別project slugはsnapshot rootに付与しない>`
- Work Item Tracker: `<tracker reference>`

ChatGPT環境ではrouting index §2.2によりLibrary Adapter / Space Adapterを独立して解決する。既存のlocatorと適格なbindingを維持し、UI名の変更だけで移行・複製しない。Page ID、file identity等の物理locatorは使用Adapterに従う。

## Durable log

durable logを使うprojectだけ記載する。対象外なら `N/A`。

- Log Core: `specs/log/LOG_CORE_v1.0.md` or `N/A`
- Plugin: `<plugin path or N/A>`
- Canonical log: `<path/store reference or N/A>`
- Format / schema: `<format and version or N/A>`
- Writer: `<workflow/tool/store append mechanism or N/A>`
- Concurrency control: `<serialization/atomic append/create-only/HEAD guard or N/A>`
- Logging failure recovery: `<procedure or N/A>`

## Decision Journal (optional)

決定ログを採用するprojectだけ記載する。未採用なら `N/A`。Journalはcurrent AISPECやIssueなどの正本を置き換えない。

- Decision Journal: `enabled | N/A`
- Canonical event store / schema: `<locator or N/A>`
- Authority mapping / scope resolver: `<references or N/A>`
- Event reader / writer / concurrency control: `<references or N/A>`
- Snapshot / projector version: `<references or N/A>`
- Failure recovery / reconciliation: `<procedure or N/A>`

## Project-specific guardrails

- <project固有rule>

## Validation entrypoints

- Build: `<command>`
- Test: `<command>`
- Other QA: `<reference>`
