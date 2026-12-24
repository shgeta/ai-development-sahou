# PROJECT BOOTSTRAP template

このprojectでAI開発を開始・再開する時の固定入口。

> **このひな形の使い方（projectのBootstrapへは写さない）**
>
> - 節を削らない。使わない節は `N/A` と書く。短くまとめる場合も、`Common SAHOU` の Startup rule と、`SAHOU modules` の Required / Conditional の区分は残す。
> - `Conditional` は、きっかけ（どの操作を始める前に読むか）と、読むmoduleまたは個別作法の入口を対で書く。参照先だけを並べると、作業中にきっかけが来ても読み込みが起きない（Startup rule 10・11・14）。

## Common SAHOU

- Repository: `shgeta/ai-development-sahou`
- Ref: `main`
- Load mode: `routed`
- Acquisition entrypoint: `README.md` の Repository snapshot 起動手順（Adapter 読込前）
- Routing index: `specs/README_共通仕様セット.md`
- Cache mode: `shared exact-SHA snapshot`
- Shared cache role: read optimization only
- Authority: GitHub repository ref / exact commit / tree

### Repository snapshot の起動手順（Adapter 読込前）

この節は共通 SAHOU README の起動手順を持ち運ぶための要約であり、独立した取得仕様ではない。作法取得を開始する前にこの要約を読み、取得に必要な規則を適用する。要約だけで取得経路を解決できない場合は対象 exact revision の README の起動手順を先に読む。共通仕様の revision が解決できた後は当該 revision の規則を使用する。

対象 repository と ref（明示 pin を含む）を確認し、exact commit SHA / Git tree SHA を解決する。現在の実行環境で適格な完全取得経路を次の順で試み、成功した経路で完全取得の探索を終了する。

1. 同一 repository / commit の検証済み snapshot があれば再利用する。
2. 既存の認可済み Actions artifact を検索する。GitHub API の `GET /repos/{owner}/{repo}/actions/artifacts`（ページ送りも確認）または同等の一覧操作で、対象 SHA の snapshot を探す。未失効で対象 repository・revision に一致する artifact の ID を選び、`download_workflow_artifact(repo_full_name, artifact_id)` 相当の ZIP 一括取得操作で回収する。返された file reference を現在の実行環境で読み込み、展開・検証する。共通 SAHOU 自身では `sahou-exact-snapshot-{commit SHA}` が既存 workflow の artifact 名である。
3. 既存 snapshot を取得・検証できなければ、認可された Git clone / archive で対象 exact commit を直接取得する。
4. 直接取得不能なら、対象 repository が定義した認可済み snapshot workflow を対象 revision で起動し、完了後に 2 の回収を行う。起動機能がなければ既存の snapshot-request 経路を確認する。利用できない workflow や request 経路を推測で作成・実行しない。書込みを伴う操作は別途適用される認可・作業規則に従う。
5. 適格な一括取得経路で取得・検証できない場合は、同じ exact revision の routing index と必要作法を個別取得し、SEARCH + closure に移る。失敗した同一条件を反復しない。

ZIP の取得成功だけでは完了ではない。repository identity、対象 commit/tree、archive/manifest のハッシュ、展開後の全 tracked file と tree manifest・file hashes の対応を検証する。安全に展開できない archive、欠損、revision 不一致、未取得の範囲は完全取得と認定しない。file reference を実際に読み取れない環境も未取得とする。認可・機密境界を維持し、署名付き URL や認証情報を記録しない。詳細は routing index §2.0a と GitHub Adapter に従う。全 snapshot を会話 context へ展開せず必要作法だけを load する。

### Startup rule

1. `shgeta/ai-development-sahou` のtarget refからexact commit SHAを確認する。
2. 上記のRepository snapshot起動手順に従い、同一SHAの検証済みsnapshotを再利用し、miss時は適格な一括取得経路を試す。一括取得が成立しなければ同じSHAの部分取得へ進む。
3. どちらの経路でもrouting indexと共通必読module `specs/core/WHEN_IN_DOUBT_v1.0.md` を読み、Common SAHOUをbaselineとする。
4. このBootstrapからProject Localの有無とcurrent locationをresolveする。
5. Project Localが存在する場合は、適用するProject Local仕様を先にloadし、index / applicable explicit override / mapping / extension / required Adapter referenceを読む。
6. Common SAHOUへProject Localのexplicit overlayを適用し、このprojectのEffective SAHOUを構成する。Project LocalがN/Aなら Common SAHOU をそのままEffective SAHOUとする。
7. 以後のrouting、Adapter解決、folder/path解決、authority解決はEffective SAHOUに従う。
8. 調査・取得等に必要な適用作法を先に確認してloadし、project固有authority、Current State、Open Work Item、actual taskを確認する。
9. 共通及びprojectの Required SAHOU modulesをloadする。既に同じrevisionの規則をload済みなら重複読込は不要。
10. task triggerに一致するConditional modulesだけをloadする。
11. 個別作法を適用する場合は、初期適用・途中適用ともにrouting index §2.0に従い、正本Bootstrapと指定必読規則を先にloadする。その後、selected moduleの明示dependency closureだけを追加loadする。
12. cache snapshot全体やProject Local全体をconversation contextへ展開しない。
13. routing index §2の読込完了条件を確認する。一括取得の成否にかかわらず、必要作法を確定し実際にloadした範囲の作業を開始する。未解決・未読込の作法に依存する操作は保留する。
14. 作業中に新しいtriggerが発生した時は追加作法をloadし、影響する操作の開始前に再判定する。
15. `SAHOU_FULL.md` 等の派生full bundleをauthorityとして使用しない。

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

projectで使うものだけ残す / 追加する。各項目は「きっかけ: 読むもの」の形で書く。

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
- Individual SAHOU（project / domain / tool固有の作法集合。routing index §2.0）:
  - 適用する個別作法ごとに、きっかけと正本入口を1行で書く。常に適用する個別作法は Required へ書く
  - `<きっかけ: この種類の操作を始める前>`: `<individual SAHOU repository>@<ref>` の `<path>/PROJECT_BOOTSTRAP.md`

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
