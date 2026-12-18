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

### Startup rule

1. `shgeta/ai-development-sahou` のtarget refからexact commit SHAを確認する。
2. shared cacheの同一SHA snapshotをresolveし、integrityを確認する。miss時だけexact repository snapshotを取得・更新する。 取得不能時はrouting index §2.0aおよび対応Adapterに従い代替経路を解決し、部分取得と完全取得を区別する。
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
