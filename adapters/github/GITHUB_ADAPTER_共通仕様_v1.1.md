# GitHub Adapter 共通仕様 v1.1

- Updated: 2026-12-22
- Supersedes: `GITHUB_ADAPTER_共通仕様_v1.0.md`
- Status: APPROVED
- Parent model: `AI開発基盤抽象化共通仕様_v1.2.md`
- Scope: GitHub固有機能をlogical platform rolesへmappingするAdapter

## Mapping

| Logical role | GitHub implementation |
|---|---|
| Versioned Repository | GitHub repository / Git repository |
| Work Item Tracker | GitHub Issues |
| Change Review | GitHub Pull Requests |
| Exact Revision Identity | Git commit SHA |
| CI / Validation Runner | GitHub Actions workflows / jobs |
| Remote Execution Runner | GitHub Actions runner |
| Durable Artifact Store | GitHub Actions artifacts / Releases等、project policyで指定した永続・半永続領域 |
| Local Working Copy | local Git checkout / worktree（GitHubそのものではなくGit working copy） |

## Rule

共通仕様では `Work Item Tracker`、`Versioned Repository`、`CI / Validation Runner` 等のlogical roleを定義し、GitHubを使用するprojectでは本AdapterによりGitHub Issues / repository / Actions等へmappingする。

既存の `GITHUB_AI作業運用共通仕様` はGitHub Adapter固有のoperational specificationとして扱い、製品非依存なcore conceptそのものとは区別する。

GitHubを使用しないprojectでは、同等のlogical roleを持つ別Adapterを使用してよい。

`gh` の一部コマンドが使えない環境では、同じ操作をGitHub REST API（`gh api` 等）で行う。認可の不足や拒否を回避する目的では使わない。

## Repository retrieval fallback (Issue #49)

対象repository/refをexact commit SHAに解決し、現在のruntimeで利用可能な経路を次の順に確認する。

1. 検証済み同一SHAの既存snapshotを再利用する。Actions artifacts一覧（`GET /repos/{owner}/{repo}/actions/artifacts`、ページ送りを含む）から未失効・対象revisionの既存snapshotを検索し、artifact ID を指定した `download_workflow_artifact` 相当の操作でZIPを一括回収してもよい。回収後にfile referenceの読み込み・展開・repository/commit/tree・全tracked filesとmanifest/hashを検証する。ファイル参照の返却だけを完全取得としない。
2. 認可されたGit cloneまたはarchive取得を試す。取得結果のcommit/treeと必要なintegrityを検証する。
3. 直接取得不能なら既存の認可済みActions snapshot workflowをexact SHA指定で起動し、artifactとmanifestを回収・検証する。直接起動不能ならprojectが定義するsnapshot-request branch等の既存経路を確認する。branch作成等の書込みは別途適用される認可・作業規則に従う。
4. 上記が利用不能ならexact-ref個別ファイル取得とSEARCH + closureへ切り替える。検索結果がdefault branch由来の場合も本文は対象exact refで確認する。

起動時の具体的な入口は [README](../../README.md#repository-snapshot-の起動手順adapter-読込前) および [Bootstrap template](../../templates/PROJECT_BOOTSTRAP.md) とし、本Adapterの先読みは要求しない。

GitHub運用仕様 §4.3 / §4.7 の archive metadata、LFS・submodule 等の扱い、再利用・保管規則を維持する。

取得経路、対象SHA、成功・失敗理由、取得範囲、未取得範囲を区別して記録する。条件が変わらない失敗経路は反復しない。部分取得を完全snapshotとして保存・認定せず、古いsnapshotや異なるrevisionで代用しない。全取得不能だけで独立した作業を停止せず、不足する根拠や完全性に依存する操作のみ保留する。認可不足を別アカウントや権限昇格で回避しない。
