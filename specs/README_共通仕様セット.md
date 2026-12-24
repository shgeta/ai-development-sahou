# AI共通仕様 / GitHub / AISPEC セット README

- Updated: 2026-12-22
- Scope: AI/人間がGitHub repository上で仕様を読み、作業し、commit/CIまで安全に進めるための共通仕様セット
- Legacy Library locator (existing binding only): `/AI共通仕様_GitHub_AISPEC/`

## 1. このフォルダの役割

このフォルダは、AIがrepository作業を行う際に共通で参照する仕様群をまとめた入口である。

目的は、次を別々のauthorityとして明示し、会話上の暗黙知へ依存しないこと。

1. 仕様そのものをどう記述・解釈するか
2. GitHub上の作業をどう開始・記録・commit・CI・引継ぎするか
3. large text / 複数file / 長時間validationをどう安全にcommitするか
4. Safe Commit Engineを実際にどう使うか
5. production Web siteの変更履歴をどうappend-onlyで追跡するか
6. scheduled / unattended taskがcanonical authorityを直接変更せず、追加の人間対話なしに結果を永続化するstaging経路をどう構成・検証するか


## 1.1 Public-safe by construction

この共通仕様folderは、将来そのままpublic repositoryへ公開され得る内容として維持する。

- project固有データ、private repository名、顧客名、個人名、実Issue/commit識別子、secret等を共通仕様へ入れない。
- 実project由来の名前や検証データをexampleへ流用しない。exampleはsynthetic dataを使う。
- Hidden Fact Registryは解析系projectで使用できる任意のproject固有authorityであり、内容そのものを共通仕様folderへコピーしない。
- 共通仕様へ昇格させる場合は、project固有identifierを除去し、一般化したrule / patternだけを移す。
- 「公開時に後で消す」運用を採用せず、常時public-safeであることを要求する。

詳細なguardrailは `GITHUB_AI作業運用共通仕様_v1.19.md` の `Common specification public-safety rule` をauthorityとする。

### 1.2 AISPECのphysical model

AISPECは単一fileを正本とする文書ではなく、SEARCH + specification closureで必要rule集合を復元するlogical distributed specification databaseとして扱う。physical fileはshardであり、既存recordのUPDATE/DELETEはPATCH、新規recordのまとまった追加はNEW SHARD、大規模semantic/schema再編はMIGRATION、意味を変えない物理整理はAISPEC Hygieneとする。routine full-file replacementは使用しない。

## 2. Routed loading

SAHOUは原則として**全fileを毎回loadしない**。

session開始時は [共通READMEの起動手順](../README.md#repository-snapshot-の起動手順adapter-読込前) に従って取得作法を解決・適用する。一括取得経路とexact-ref部分取得経路は、以降の同じ採用・展開手順に合流する。

1. `specs/README_共通仕様セット.md` をrouting indexとして読む。
2. 必読moduleとして `specs/core/WHEN_IN_DOUBT_v1.0.md` を毎回loadする。通常案件を含み、Researchの選択や迷いの発生を待たない。
3. projectの `PROJECT_BOOTSTRAP` からProject Localの有無とcurrent locationをresolveし、存在する場合は適用するProject Local仕様を先にloadし、index / applicable explicit override / mapping / extension / required Adapter referenceを読む。Common SAHOUをbaselineとしてProject Localのexplicit overlayを適用し、Effective SAHOUを構成する。Project LocalがN/AならCommon SAHOUをそのままEffective SAHOUとする。
4. 以後のrouting / Adapter / folder-path / authority解決はEffective SAHOUに従う。操作に必要な作法はその操作前にloadする。
5. projectの current spec / Open Issue / taskを確認する。
6. 共通必読・project必読・task triggerに一致するmoduleを選択しloadする。個別作法は§2.0の入口と指定必読規則をloadする。選択moduleが他moduleをdependencyとして要求する場合、そのclosureだけ追加loadする。
7. 以下の読込完了条件を確認し、完了した範囲の作業を開始する。
8. 作業中に新しいtriggerが発生した場合は、その操作に必要な規則の採用・展開と読込完了判定を追加で行う。
9. exact-SHA cacheやProject Localが多数fileを保持していても、全体をcontextへ展開しない。

**読込完了条件（対象作業ごと）**

- 対象作業に適用する正本・revision、共通・project / individual必読規則、適用trigger、explicit dependency closureが解決され、必要な規則を実際にloadしている。適用判断に必要な入口や規則集合が未解決のまま完了とはしない。
- 一括取得済み、ZIP / file reference受領済み、file一覧取得済みであることは、作法をloadしたことの代替にならない。一括取得できなくても、適用する必要作法が同じ正本・revisionから取得されload済みなら、読込は完了できる。
- 未取得・未読込・適用未解決の作法と、その作法に依存して保留する操作を明示する。全体snapshotの有無だけで可否を判定せず、必要作法を読込済みの独立した作業は進めてよい。

### 2.0a Repository取得経路の解決（必読）

開始・再開時、既存Bootstrapを含め、対象repositoryのexact revisionと現在の取得能力を確認する。検証済み同一revision snapshot（既存Actions artifactの一覧・ZIP一括回収を含む）、直接取得、認可済みremote snapshot生成・回収、exact-ref部分取得とSEARCH + closureの順で適格な経路を解決する。Common SAHOU自身の取得時には、Adapterの事前読込を要しない [READMEの起動手順](../README.md#repository-snapshot-の起動手順adapter-読込前) を使用する。具体的なGitHub経路は [GitHub Adapter](../adapters/github/GITHUB_ADAPTER_共通仕様_v1.1.md) を参照する。条件が変わらない失敗経路を反復しない。部分取得は完全取得と区別し、上記の採用・展開手順へ合流する。不足する根拠に依存する操作だけを保留する。権限・integrity・明示pinを緩和しない。

### 2.0 個別作法の起動入口（必読）

独立した個別作法（project / domain / tool固有の作法集合）を適用する場合、初回のstartup時に適用が判明したものも、作業途中で新たに適用が判明したものも、個別規則の検索・解釈・実行に先立ち、その作法の正本 `PROJECT_BOOTSTRAP` を必ずloadする。個別作法の入口が別名で明示されている場合は、その正本入口を使用する。exact revision pinがある場合は維持する。

個別作法のBootstrapは、適用条件、必読規則、検索対象となる仕様集合、依存作法、必要な検証・記録要件を直接または明示参照により解決できる固定入口とする。Bootstrapが指定する必読規則をloadし、その他の規則はtaskに必要なSEARCH + specification closureにより取得する。依存する個別作法にも同じ入口規則を適用する。適用外の個別作法や全規則の一律読込を要求しない。

入口の所在・正本・取得可否が未確認の場合はその状態を明示し、未確認の規則を推測で適用しない。影響する処理を保留し、独立して実行可能な作業と区別する。本規則は既存の共通必読module、共通routing tableによるmodule読込、Project Local overlayを省略する根拠にはならない。

### 2.1 Routing table

| Trigger | Load |
|---|---|
| すべての案件の開始・再開（必読） | `specs/core/WHEN_IN_DOUBT_v1.0.md` |
| GitHub repositoryで作業する | `GITHUB_AI作業運用共通仕様_v1.19.md` |
| AISPECの意味変更・closure・RULE_IDを扱う | AISPEC v1.2 + GitHub運用 |
| Project Localを使用する | `SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md` + Project Local index |
| scheduled / unattended production taskを作成・再有効化する、またはstaging storeを選定・生成・検証・fallback利用する | `TASK_STAGING_STORE_AISPEC_v1.2.md` + `SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md` + product Adapter + project Adapter/certification if available |
| durable logを設計・記録する | `LOG_CORE_v1.0.md` |
| 決定の追記ログを導入・利用・復元する | `LOG_CORE_v1.0.md` + `DECISION_JOURNAL_PLUGIN_v0.1.md` |
| 決定ログの競合を検出・統合する | 上記 + `DECISION_CONFLICT_RESOLUTION_v0.1.md` |
| 決定ログのsnapshot/replayを使用する | 上記 + `DECISION_SNAPSHOT_v0.1.md` |
| production Web update logを扱う | Log Core + `WEB_UPDATE_LOG_PLUGIN_v1.0.md` |
| Researchを扱う | Research Core + Research Evidence Core + taskに必要なResearch plugin |
| 化学物質のidentity / transformation / degradation / stabilityを扱う | Research Core + Research Evidence Core + `specs/research-evidence/plugins/chemical/CHEMICAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md` |
| 原料としての用途・目的機能・処方適性・sourcing/commercial評価を扱う | Chemical Research dependency closure + `specs/research-evidence/plugins/chemical/RAW_MATERIAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md` |
| Safe Commit発動条件に該当する | Safe Commit AISPEC、実操作時のみReference |
| ChatGPT環境でPersistent Project Store / Task Staging Store candidate mappingが必要 | 下記のChatGPT store routingに従い、Library AdapterまたはSpace Adapterを選択する |
| GitHub等その他product mappingが必要 | 対応Adapter |
| 上記に該当しない | 無関係なoptional moduleをloadしない |

project固有authority / Open Issue確認はroutingとは別に省略しない。

### 2.2 ChatGPT store routing (Issue #41)

Library AdapterとSpace Adapterは独立したproduct capability mappingであり、相互の新版ではない。利用可能なUI名・契約名だけで切り替えない。既存のLibrary/Space bindingおよびProject Localの明示mappingを維持し、現在のruntimeで実際に解決できるdestination identity、対象payload、read/write/delete/recovery capability、権限を確認する。

| 適用条件 | Adapter |
|---|---|
| 既存のLibrary path/file/folderまたは同等のLibrary file operationを使用する | `adapters/chatgpt/CHATGPT_ADAPTER_共通仕様_v1.3.md` (Library Adapter) |
| Space / Page / Page attachmentとして扱う | `adapters/chatgpt/CHATGPT_SPACE_ADAPTER_共通仕様_v1.1.md` |
| どちらも適格で新規・未bindingのstoreが必要 | payload・scope・権限に適合する一方を選び、locatorと選択理由を記録する。Page-nativeな用途ではSpaceを候補とし、exact byte fileはbyte-preserving経路を優先する |
| どちらも不適格 | 別の適格storeを解決する。なければunsupported / SAVE_FAILEDを明示する |

Task Staging Storeでは先にvalid certified Project Local Adapterを確認し、失敗時はTask Staging Store AISPECの再検証・fallbackに従う。未certifiedの既定routeは既存の適格bindingを優先する。複数surfaceが同一backing resourceを指す場合、二重保存しない。既存bindingの未解決は自動migrationや新しい保存先の作成を許可しない。安全な一時fallbackを使う場合は既存bindingとは別であることを記録する。

従来のPROJECT BOOTSTRAPがrouted current SAHOUとしてv1.18以前のGitHub運用specを参照する場合、現行v1.19を読む。明示的なexact revision/version pinは勝手に解除しない。旧版中のLibrary表記が単なるlogical role例なら、現行Adapter mappingを使用する。明示されたLibrary locatorは既存bindingとして扱い、Space locatorへの機械的置換をしない。

## 3. 各ファイルのauthority

| FILE | ROLE | AUTHORITY | 主な対象 |
|---|---|---|---|
| `core/WHEN_IN_DOUBT_v1.0.md` | 迷ったときの共通作法 | 停滞・迷いの検知と対処 | 名前と実体の照合 / 周辺検索 |
| `AISPEC_AI仕様記述共通仕様_v1.2.md` | 仕様記述・解釈の共通形式 | 仕様の意味構造 | RULE_ID / TYPE / MEANING / SCOPE / TARGET / CLOSURE / ORDER / DEPENDS_ON / SOURCE / DECISION_REF 等 |
| `AI開発基盤抽象化共通仕様_v1.2.md` | product非依存platform role | logical capability model | Persistent Store / Task Staging Store / Repository / Tracker / Runner / Adapter role |
| `TASK_STAGING_STORE_AISPEC_v1.2.md` | unattended task staging | certified staging優先 + environment default fallback + Adapter生成・scheduled acceptance・certification | route selection / default fallback / runtime eligibility / Test Task / cross-run persistence / invalidation / fail-closed |
| `SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md` | project固有SAHOU layer | Common override / project AISPEC / generated Adapter / certificationの配置・互換性 | embedded / sidecar / compatibility-first / migration boundary |
| `GITHUB_AI作業運用共通仕様_v1.19.md` | GitHub作業運用 | repository作業手順 | Issue / checkpoint / commit / tests / CI / restartability |
| `LOG_CORE_v1.0.md` | Log Core | durable log共通作法 | append-only / event identity / correction / secret exclusion / persistence safety |
| `DECISION_JOURNAL_PLUGIN_v0.1.md` | Decision Journal | 決定ログのdomain plugin | decision chunks / causality / applied state / authority |
| `DECISION_CONFLICT_RESOLUTION_v0.1.md` | Decision Conflict | 決定ログ統合時 | overlap / merge / unresolved conflict / no last-write-wins |
| `DECISION_SNAPSHOT_v0.1.md` | Decision Snapshot | 決定再生時 | derived snapshot / verified replay / recovery |
| `WEB_UPDATE_LOG_PLUGIN_v1.0.md` | Web Update Log Plugin | production Web update history | deployment lifecycle / source / target / execution / validation / rollback |
| `GITHUB_SAFE_COMMIT_ENGINE_AISPEC_v1.2.md` | Safe Commit Engineの規範仕様 | large/multi-file commit transaction | parallel prepare / HEAD guard / hash / allowlist / validation / single commit |
| `GITHUB_SAFE_COMMIT_ENGINE_REFERENCE_v1.1.md` | 実装・操作Reference | 非規範の実行説明 | CLI / GitHub Actions / executor / performance observation / limitation |
| `specs/research-evidence/plugins/chemical/CHEMICAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md` | Chemical Research Plugin | chemical species / transformation / degradation / stability semantics | species identity / derivative-reference relation / product formation / mass balance / structural motif retention |
| `specs/research-evidence/plugins/chemical/RAW_MATERIAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md` | Raw Material Research Plugin | intended-use evaluation layered on Chemical Research | intended function / formulation suitability / functional consequence / supplier / sourcing / commercial interpretation |

## 4. authorityの境界

### AISPEC

AISPECは「仕様をどう表現し、AIがどう解釈するか」を定義する。

repositoryのIssue運用やcommit手順そのものは `GITHUB_AI作業運用共通仕様` が担当する。

### Platform / Task Staging / Project Local

`AI開発基盤抽象化共通仕様_v1.2.md` は製品非依存のlogical roleを定義する。

Task Staging Storeはscheduled / unattended task用の非canonical保存roleであり、`TASK_STAGING_STORE_AISPEC_v1.2.md` がcertified route優先、environment default fallback、setup、Adapter生成、scheduled acceptance、certification、runtime failureの意味を定義する。

Project LocalはCommonそのものを複製する場所ではなく、project / environment固有の差分・生成Adapter・certification等を保持するlayerである。`Local` はmachine-local temporary workspaceを意味しない。Commonをbaselineとし、Project Localのexplicit override / mapping / extensionをoverlayした結果をEffective SAHOUとして使用する。

ChatGPT環境では§2.2に従い独立したLibrary AdapterまたはSpace Adapterを選ぶ。valid certified Task Staging Adapterがなければ、runtimeで適格なproduct-specific default noncanonical fallbackを使用できる。fallback保存は `DEFAULT_FALLBACK_SAVED` とし、certified staging / canonical ingestionと区別する。certificationは後からscheduled acceptanceで取得し、その後の実行で優先利用する。default fallbackが使えない場合もrepository / Issue / canonical evidence等へ自動fallback writeしない。

### GitHub AI作業運用

GitHub作業では原則として以下をauthorityとする。

- 1作業テーマ = 1 Issue
- AISPECはcurrent semantic authority、Issueはcanonical change unit / semantic decision history、commit/PRはexact diffとする
- semantic changeはIssueなしのcommitだけで完結させず、AISPEC `DECISION_REF` ↔ Issue affected RULE_IDを双方向に追跡可能にする
- Issueで作業branch / HEADを確定し、書込み前に現在のcheckout branchとの一致を確認する。local worktree pathはhandoff authorityにしない
- branchを作成した場合はIssueに Branch Class / Merge Intent / Branch State / Review or Expiry / Keep or Drop Ruleを記録し、mergeするbranchと捨ててよいbranchを明示する
- 新branch作成前にBranch Drain Gateを行い、MERGE_READYなbranchを先に閉じる。Persistent Project StoreのCurrent Stateにはactive branch inventoryとmerge orderをmirrorする
- HANDOFF専用commitを作らない
- 重要checkpointはIssueコメントへ残す
- repository / current spec / current Issueを古い会話より優先する
- tests / CIをcommit SHAまで追跡する
- containerの外部アクセス制限時はGitHub Actionsで取得し、repository全体・巨大fileを含めartifactとして回収して作業継続する
- 重いlocal commandは安全に分離・並行実行し、待ち時間中に依存しない作業を進める
- pytestはすべての実行経路でproject固有の `PYTHONPATH` を明示し、canonical値をBOOTSTRAPへ記録する
- projectの継続作業に必要な固定情報を追加・変更した場合、同じ変更単位でPROJECT BOOTSTRAPから到達可能にする
- Persistent Project Storeへ保存するuser受領データはrepository / project単位の専用領域へ集約し、同一案件で再利用する。独立案件を収容するmiscの個別project rootはGitHub運用spec §4.5に従いrepository identity + stable project slugで分離する。新規project専用Spaceの表示名はSpace Adapter §5.1に従う
- GitHub repository全体の再利用snapshotはlogical layout `/GitHubRepos/<owner>__<repo>/repo-snapshots/` にexact SHA/hash/manifest付きで保持し、artifactは原則30日、store内snapshotはcurrent + previous 1世代でrotationする。物理locatorはAdapterで解決する
- project全体とactive Issueのcurrent focus / 順序 / blocker / nextはPersistent Project StoreのCurrent Stateで共有してよいが、Issueにできる大きさの作業はIssueを主としSTATEだけで抱え続けない

### Log Core / Plugins

Log Coreはdomain非依存のappend-only / correction / persistence / traceabilityを定義する。ログを扱うtaskでだけloadする。

production Web updateでは `LOG_CORE_v1.0.md` に加えて `WEB_UPDATE_LOG_PLUGIN_v1.0.md` をloadする。read-only preflightはproduction updateそのものではないが、後続deploymentのevidenceとして参照してよい。

他domainのログ作法は将来別pluginとして追加し、Log Coreへdomain語彙を持ち込まない。

### Research Evidence domain Plugins

Chemical / raw-material research uses an explicit nested dependency:

```text
Research Core
  -> Research Evidence Core
       -> Chemical Research Plugin
            -> Raw Material Research Plugin
```

- Chemical Research is value-neutral about intended use: it records species identity, transformation, product formation, mass balance, motif retention, and condition-qualified chemical stability.
- Raw Material Research adds use-context semantics such as intended function, formulation suitability, functional consequence, supplier/specification evidence, sourcing, regulatory applicability, and commercial interpretation.
- Selecting Raw Material Research MUST load Chemical Research through dependency closure.
- Selecting Chemical Research alone MUST NOT load Raw Material Research.
- Physical folder nesting is for discoverability only; the plugin metadata defines semantic dependency.

Paper / Analysis plugins remain orthogonal and are loaded only when their trigger is present.

### Safe Commit Engine

次の場合はSafe Commit Engineを第一候補として検討する。

- 大きい既存UTF-8 text fileを変更する
- 複数fileのdiff/hash生成が重い
- connector経由のfull-file replacementが遅い・不安定
- validationがlocal tool実行枠を超える可能性がある
- exact HEAD / result hash / changed-path allowlistをtransactionとして固定したい

基本形:

```text
parallel prepare
  -> verified patch bundle
  -> exact HEAD guard
  -> isolated candidate validation
  -> single commit
  -> target fast-forward / push
```

commit/refを動かすfinal transaction自体は並列化しない。

## 5. 競合時の優先順位

同一事項について複数の記述がある場合、原則として次で解決する。

1. repositoryのcurrent spec / 明示されたProject Local override / project固有authority
2. current Open Issueで明示された作業Scope・Acceptance criteria・設計判断
3. 対象処理に特化した共通仕様（例: `LOG_CORE` + selected plugin, `GITHUB_SAFE_COMMIT_ENGINE_AISPEC`）
4. 一般的なGitHub作業運用仕様
5. AISPEC共通記述形式
6. Reference / example / 非規範の性能観測
7. 古い会話・古いhandoff・deprecated/history資料

ただし、project固有仕様が共通仕様の安全条件を意図的にoverrideする場合、そのoverrideは明示的に記録する。暗黙の上書きはしない。Project Localを使う場合もoverride対象・理由・scopeを追跡可能にする。

## 6. PROJECT BOOTSTRAPからの参照

GitHubを継続作業に使うprojectでは、PROJECT_BOOTSTRAPへ `Load mode: routed` を記録する。

Bootstrapは最低限次を明示する。

- SAHOU repository / ref
- routing index
- Project Local location / mode / index or N/A
- GitHub work時のGitHub運用spec
- projectで常用するoptional module
- task条件付きで読むplugin / specialized spec
- 適用する個別作法（§2.0）の正本入口と、その適用きっかけ。常に適用するものは必読として、操作に応じて適用するものは条件付きとして書く
- project固有authority / Current State / Work Item
- Task Staging Adapter / certificationを使用する場合はそのreference

例:

```text
Required SAHOU modules:
- specs/core/WHEN_IN_DOUBT_v1.0.md
- specs/github/GITHUB_AI作業運用共通仕様_v1.19.md

Conditional modules:
- production web update:
  - specs/log/LOG_CORE_v1.0.md
  - specs/web/WEB_UPDATE_LOG_PLUGIN_v1.0.md
- Safe Commit trigger:
  - specs/safe-commit/GITHUB_SAFE_COMMIT_ENGINE_AISPEC_v1.2.md
- <individual SAHOU trigger: この種類の操作を始める前>:
  - <individual SAHOU repository>@<ref> <path>/PROJECT_BOOTSTRAP.md
```

全文を各projectへ複製せず、必要moduleへの参照を持たせる。条件付きmoduleと個別作法は、参照先だけでなく、読むきっかけを対で書く。Bootstrapを短くまとめる場合も、必読と条件付きの区分、および作業中のtrigger発生時に追加loadする手順（§2の手順8）への到達を落とさない。

## 7. Version / history運用

- 同名仕様の新版を作る場合、旧版を黙って書き換えずversionを上げる。
- 現行版をこのREADMEの一覧・読む順番へ反映する。
- 旧版は必要に応じて `history/` へ移動する。
- `DRAFT` / `PROPOSED` / `APPROVED` / `DEPRECATED` 等のstatusは各仕様本文をauthorityとする。
- Referenceは規範仕様より優先しない。
- 既存projectではmigration回避自体を目的にせず、migration / Project Local adaptation / hybridのcost・risk・保守性を比較して選ぶ。

## 8. 現行セット

```text
specs/
├── README_共通仕様セット.md
├── core/
│   └── WHEN_IN_DOUBT_v1.0.md
├── aispec/
│   └── AISPEC_AI仕様記述共通仕様_v1.2.md
├── github/
│   └── GITHUB_AI作業運用共通仕様_v1.19.md
├── log/
│   └── LOG_CORE_v1.0.md
├── web/
│   ├── WEB_UPDATE_LOG_PLUGIN_v1.0.md
│   └── WEB_SITE_UPDATE_LOG_共通仕様_v1.0.md  # deprecated legacy entrypoint
├── platform/
│   ├── AI開発基盤抽象化共通仕様_v1.2.md
│   ├── TASK_STAGING_STORE_AISPEC_v1.2.md
│   ├── SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md
│   └── SAHOU_SHARED_CACHE_CONTRACT_v1.1.md
└── safe-commit/
    ├── GITHUB_SAFE_COMMIT_ENGINE_AISPEC_v1.2.md
    └── GITHUB_SAFE_COMMIT_ENGINE_REFERENCE_v1.1.md
```

Research Evidence domain plugins currently include:

```text
specs/research-evidence/plugins/
├── PAPER_RESEARCH_SCHEMA_PLUGIN_v0.1.md
├── ANALYSIS_RESEARCH_SCHEMA_PLUGIN_v0.1.md
└── chemical/
    ├── CHEMICAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md
    └── RAW_MATERIAL_RESEARCH_SCHEMA_PLUGIN_v0.1.md
```

Raw Material is semantically nested under Chemical by explicit dependency, not by folder position alone.

Research / Adapter等はtask trigger時にroutingして読む。ChatGPTの保存Adapterは§2.2を参照する。

- Library Adapter: `adapters/chatgpt/CHATGPT_ADAPTER_共通仕様_v1.3.md` (unchanged)
- Space Adapter: `adapters/chatgpt/CHATGPT_SPACE_ADAPTER_共通仕様_v1.1.md` (independent)

このREADMEは入口・routing用であり、各仕様本文の意味を置き換えない。
