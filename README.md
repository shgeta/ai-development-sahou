# AI Development SAHOU（作法）

AIと人間が継続的に開発するための、仕様記述・作業管理・記録・変更・検証の共通作法です。

## ねらい

このリポジトリでは、会話の記憶や特定サービスの暗黙仕様に依存せず、別のAI・別のチャット・別の担当者でも作業を再開できる開発運用を整理します。

中心となる考え方は次のとおりです。

- **AISPEC**: 現在の意味を、ファイル位置や章順に依存せず機械的に復元できる仕様記述
- **分散仕様データベース**: 仕様は複数shardへ分散保存でき、SEARCH + specification closureで必要集合を復元する
- **Work Item / Issue**: 議題・判断・成功/失敗を含む履歴の正本
- **Current State / Status**: activeな現在地・focus・blocker・nextの補助盤
- **Adapter**: ChatGPTやGitHub等の製品固有機能を、製品非依存の論理役割へ対応付ける
- **Task Staging Store**: scheduled / unattended taskがcanonical authorityを直接変更せず、追加の人間対話なしに結果を永続化する非canonical保存role
- **SAHOU Project Local**: project / environment固有のCommon override、AISPEC、生成Adapter、certification等を保持するlayer
- **Log Core**: domain非依存のappend-only / correction / persistence / traceability作法
- **Log Plugin**: Web update等、必要なdomainだけCoreへ追加する
- **Decision Journal**: 決定を追記型のチャンクとして記録し、scope・authority・因果関係により競合統合と現在状態の再構成を行う（採用projectのみ）
- **Safe Commit Engine**: 大きな変更をfull-file replacementに頼らず、安全なpatch bundleとして適用する

## 基本フロー

```text
conversation
  -> trackable topic
       -> Status + Work Item
  -> adopted semantic truth
       -> AISPEC / current specification
  -> exact change
       -> versioned repository / commit
  -> validation evidence
       -> CI / tests / Work Item
  -> unattended intermediate resultが必要な場合
       -> certified Task Staging Store Adapter
       -> 未certifiedならenvironment default noncanonical fallback
  -> durable loggingが必要な場合
       -> Log Core + selected plugin
```

Work Itemは成功時だけ残すものではありません。失敗・却下・中止・保留・no-change・調査のみの場合も、議題として扱った履歴として保持します。

Task Staging Storeへの保存はcanonical ingestionではありません。staging resultをcanonical authorityへ反映する場合は、別途reconciliation / canonical writeの責務を実行します。

## 構成

### Core
- [When in Doubt — 迷ったときの作法 v1.0](specs/core/WHEN_IN_DOUBT_v1.0.md)（全案件のBootstrapで必読）
- [AISPEC v1.2](specs/aispec/AISPEC_AI仕様記述共通仕様_v1.2.md)
- [Continuous Conversation Distillation shard](specs/aispec/AISPEC_AI仕様記述共通仕様_v1.2_SHARD_CONTINUOUS_DISTILLATION.md)
- [AI開発基盤抽象化 共通仕様 v1.2](specs/platform/AI開発基盤抽象化共通仕様_v1.2.md)
- [Task Staging Store AISPEC v1.2](specs/platform/TASK_STAGING_STORE_AISPEC_v1.2.md)
- [SAHOU Project Local AISPEC v1.1](specs/platform/SAHOU_PROJECT_LOCAL_AISPEC_v1.1.md)

### Adapters
- [ChatGPT Library Adapter v1.3](adapters/chatgpt/CHATGPT_ADAPTER_共通仕様_v1.3.md)
- [ChatGPT Space Adapter v1.1](adapters/chatgpt/CHATGPT_SPACE_ADAPTER_共通仕様_v1.1.md)
- [GitHub Adapter v1.0](adapters/github/GITHUB_ADAPTER_共通仕様_v1.0.md)

### GitHub運用
- [GitHub AI作業運用 共通仕様 v1.19](specs/github/GITHUB_AI作業運用共通仕様_v1.19.md)
- [Conversation-to-Authority Sync](specs/github/GITHUB_AI作業運用共通仕様_v1.15_SHARD_CONVERSATION_SYNC.md)
- [Status + Issue Binding](specs/github/GITHUB_AI作業運用共通仕様_v1.15_SHARD_STATUS_ISSUE_BINDING.md)
- [Issue Outcome Retention](specs/github/GITHUB_AI作業運用共通仕様_v1.15_SHARD_ISSUE_OUTCOME_RETENTION.md)

### Log
- [Log Core v1.0](specs/log/LOG_CORE_v1.0.md)
- [Decision Journal Plugin v0.1](specs/log/DECISION_JOURNAL_PLUGIN_v0.1.md)
- [Decision Conflict Resolution v0.1](specs/log/DECISION_CONFLICT_RESOLUTION_v0.1.md)
- [Decision Snapshot & Replay v0.1](specs/log/DECISION_SNAPSHOT_v0.1.md)

### Web運用
- [Web Update Log Plugin v1.0](specs/web/WEB_UPDATE_LOG_PLUGIN_v1.0.md)

### Research
- [Research Core v0.1](specs/research-evidence/RESEARCH_CORE_v0.1.md)
- [Research Evidence Core Schema v0.1](specs/research-evidence/RESEARCH_EVIDENCE_CORE_SCHEMA_v0.1.md)
- [Paper Research Schema Plugin v0.1](specs/research-evidence/plugins/PAPER_RESEARCH_SCHEMA_PLUGIN_v0.1.md)
- [Analysis Research Schema Plugin v0.1](specs/research-evidence/plugins/ANALYSIS_RESEARCH_SCHEMA_PLUGIN_v0.1.md)
- [Synthetic Research Stress Test v0.1](specs/research-evidence/examples/RESEARCH_EVIDENCE_SYNTHETIC_STRESS_TEST_v0.1.md)

Researchは文献検索だけを指しません。source research、empirical investigation、data/code/log/visual analytics、evidence evaluation、synthesisを含む上位概念です。AnalyticsはResearch内のACTIVITYとして扱います。

### Safe Commit
- [Safe Commit Engine AISPEC v1.2](specs/safe-commit/GITHUB_SAFE_COMMIT_ENGINE_AISPEC_v1.2.md)
- [Safe Commit Engine Reference v1.1](specs/safe-commit/GITHUB_SAFE_COMMIT_ENGINE_REFERENCE_v1.1.md)

### 既存セットREADME
- [共通仕様セットREADME](specs/README_共通仕様セット.md)

## 製品非依存とAdapter

Coreでは `Persistent Project Store`、`Versioned Repository`、`Work Item Tracker`、`CI / Validation Runner` などの論理役割を定義します。

具体的な製品を使う場合はAdapterで対応付けます。ChatGPT LibraryとChatGPT Spaceは独立したAdapterとして扱い、既存bindingと現在の操作能力に応じて `Persistent Project Store` へ対応付けます。GitHubを使う環境では `Work Item Tracker` を **GitHub Issues** に対応付けます。具体的な選択は[共通仕様セットREADME §2.2](specs/README_共通仕様セット.md)に従います。

scheduled / unattended task用のwrite destinationは固定製品名で決めません。valid certified Task Staging Adapterがあればそれを最優先で使います。未certifiedでも、結果を失うことを避けるため、environmentが定義するdefault noncanonical staging storeへそのrunの結果を退避してよく、保存状態は `DEFAULT_FALLBACK_SAVED` としてcertified stagingやcanonical ingestionから区別します。default fallbackが利用できない場合だけ他のeligible noncanonical候補へ進み、canonical authorityへ自動fallbackしません。ChatGPT環境では、選択したLibrary / Space Adapterの現在のruntime eligibilityを確認し、条件を満たす場合に限りdefault fallbackとして使えます。UIの変更を理由に既存bindingやcertificationを移さないでください。scheduled Test TaskによるacceptanceとProject Local certificationは並行して後から進め、PASS後の実行からcertified Adapterを優先します。

## 毎回の開発開始

各projectは、SAHOU全文をproject内へ複製せず、[PROJECT_BOOTSTRAP template](templates/PROJECT_BOOTSTRAP.md) から共通SAHOUを参照します。project / environment固有の差分や生成Adapterが必要な場合は、Bootstrapから `SAHOU Project Local` を解決します。

### Startup rule collector（作法一括取得、Adapter 読込前）

**作法一括取得と repository 全体取得は別の操作である。** startup rule collector は、project の Bootstrap が指定する必読作法・依存入口・現在の Work Item 等をまとめて取得する任意の取得実装であり、JSON 等の結果を返してよい。repository snapshot は全 tracked files を対象とする exact revision の archive である。collector の出力を snapshot とみなさない。

1. 開始・再開時は対象 project の正本 Bootstrap を exact ref で確認する。全体取得の入口が未解決の場合は、この入口のみ先に取得してよい。Bootstrap に startup rule collector の記載（スクリプトへのリンク・コマンド等）があれば、個別の作法取得や全体 archive 生成を反復する前に、その実装と呼出契約を解決する。
2. collector の repository / exact revision / path（または登録済み tool identity）、実行方法、必要な runtime・認可、入出力を確認する。repository script を登録済み MCP action と仮定しない。スクリプトなら正本を取得し内容を確認して、許可済み実行環境で起動する。CLI 認証がないことと、スクリプトが存在しないことを区別する。
3. CLI が利用不能で collector が読み取り callback を公開している場合、その export を使い、利用中の GitHub connector 等の認可済み read operations に接続する。例えば `loadBootstrap({resolve, file, issue, comments})` 型の export が明示されていれば、branch/ref → exact SHA、exact-ref file → 本文/blob SHA、Issue → 本文・状態・コメント件数、comments → 全ページの取得、をそれぞれ binding する。登録されていない同名の tool を探し続けない。コネクタ名は現環境の実際の capability から解決する。認証や権限の迂回はしない。
4. collector の実行結果は対象 revision・取得本文・取得範囲・未取得・変更検知を確認する。取得完了は読了・適用確定ではない。共通必読 module、個別 Bootstrap、Project Local overlay、必要な dependency closure と照合して読み込む。不足分だけ追加取得する。
5. collector 未定義または実行不能なら下記の snapshot 取得・exact-ref 部分取得経路へ移る。失敗した同一経路を反復しない。collector の利用は repository 全体取得を必要とする作業の完全性検証を免除しない。

### Repository snapshot の起動手順（Adapter 読込前）

対象 repository と ref（明示 pin を含む）を確認し、exact commit SHA / Git tree SHA を解決する。次を上から適用し、成功した完全取得経路で止める。

1. 同一 repository / commit の検証済み snapshot があれば再利用する。
2. 既存の認可済み Actions artifact を検索する。GitHub API の `GET /repos/{owner}/{repo}/actions/artifacts`（ページ送りも確認）または同等の一覧操作で、対象 SHA の snapshot を探す。未失効で対象 repository・revision に一致する artifact の ID を選び、`download_workflow_artifact(repo_full_name, artifact_id)` 相当の ZIP 一括取得操作で回収する。返された file reference を現在の実行環境で読み込み、展開・検証する。共通 SAHOU 自身では `sahou-exact-snapshot-{commit SHA}` が既存 workflow の artifact 名である。
3. 既存 snapshot を取得・検証できなければ、認可された Git clone / archive で対象 exact commit を直接取得する。
4. 直接取得不能なら、対象 repository が定義した認可済み snapshot workflow を対象 revision で起動し、完了後に 2 の回収を行う。起動機能がなければ既存の snapshot-request 経路を確認する。利用できない workflow や request 経路を推測で作成・実行しない。書込みを伴う操作は別途適用される認可・作業規則に従う。
5. 一括取得が不可能な場合だけ exact-ref 部分取得と SEARCH + closure に移る。失敗した同一条件を反復しない。

ZIP の取得成功だけでは完了ではない。repository identity、対象 commit/tree、archive/manifest のハッシュ、展開後の全 tracked file と tree manifest・file hashes の対応を検証する。安全に展開できない archive、欠損、revision 不一致、未取得の範囲は完全取得と認定しない。file reference を実際に読み取れない環境も未取得とする。認可・機密境界を維持し、署名付き URL や認証情報を記録しない。詳細は routing index §2.0a と GitHub Adapter に従う。全 snapshot を会話 context へ展開せず必要作法だけを load する。

既存 project も、初回の共通作法取得時は上記を適用する。全体取得の入口が未解決なら、対象 exact commit のこの README だけを先に取得して解決する。個別 Bootstrap の変更や GitHub Adapter の読込を前提としない。

標準起動:

```text
PROJECT_BOOTSTRAP
  -> declared startup rule collector を解決・実行（定義・実行可能な場合）
  -> SAHOU main exact SHA確認
  -> collector の取得範囲を確認し、必要な shared exact-SHA snapshot をresolve / integrity確認
  -> routing indexを読む
  -> Project Localをresolve
  -> Common + explicit Project Local overlayでEffective SAHOUを構成
  -> 以後のrouting / Adapter / folder-path / authority解決はEffective SAHOUを使用
  -> project固有spec / Current State / Open Work Itemを確認
  -> 共通必読module（When in Doubt）をload
  -> taskに必要なSAHOU moduleを選ぶ
  -> 個別作法を適用する場合はそのBootstrap + 指定必読規則をload（routing index §2.0）
  -> selected module + dependency closureだけcontextへload
  -> 開発開始
```

shared cacheはSAHOUのauthorityではありません。authorityはGitHub repositoryのref / exact commit / treeです。

- [SAHOU Shared Cache Contract v1.1](specs/platform/SAHOU_SHARED_CACHE_CONTRACT_v1.1.md)
- [PROJECT_BOOTSTRAP template](templates/PROJECT_BOOTSTRAP.md)
- [snapshot manifest tool](tools/sahou_snapshot_manifest.py)

`SAHOU_FULL.md` のような派生統合fileは作りません。cacheはexact repository snapshotそのものを保持できますが、session contextへはroutingで選ばれたmoduleだけを展開します。

Project Localの推奨embedded locationは `<repo>/.sahou/project-local/` です。ただしthird-party repository等でtarget repositoryを変更したくない場合はsidecar配置を使用できます。Commonをbaselineとし、Project Localのexplicit override / mapping / extensionをoverlayしたものをそのprojectのEffective SAHOUとして使います。既存repositoryではmigration回避自体を目的にせず、migration / Project Local adaptation / hybridのcost・risk・保守性を比較して選びます。

## SAHOU自体の開発

このrepository自体を修正・保守する場合は、まず [SAHOU Write Lock](SAHOU_WRITE_LOCK.md) を確認します。SAHOUへのwriteはdefaultで `LOCKED` であり、明示的・task-scopedなuser unlockがある場合だけ開始できます。read-onlyの調査・review・提案はLOCKEDのまま行えます。

unlock後の開発手順は、利用者向け共通仕様とは別に [SAHOU Development Guide](DEVELOPMENT.md) を使用します。

PR merge前にAI reviewを行い、Issue / PR diff / base側関連仕様 / 周辺文脈を再確認した上で、Actions / CIとあわせて検証します。

## ライセンス

MIT License
