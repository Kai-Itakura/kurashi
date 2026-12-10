# 決定事項と未決事項

最終更新：2026-12-11

## 決定

| 項目 | 内容 |
|---|---|
| 目的 | ToDo・家計簿・買い物リストを1つのアプリで管理する。自作する |
| 運用 | 無料のクラウドで動かす。AI から操作できるようにする |
| 共有 | 複数人（家族・友人）で共有する |
| データの空間 | ToDo：個人／家計簿：グループ／買い物リスト：個人とグループ |
| 構成 | 機能ごとのマイクロサービス |
| 基盤 | Kubernetes |
| 開発スタイル | Claude Code + pstack |

## 方針（提案。変更の可能性あり）

| 項目 | 内容 |
|---|---|
| リポジトリ | モノレポ。UI も含める |
| 認証 | 専用の認証サービスに任せる。各サービスは JWT 検証と認可のみ |
| API 定義 | OpenAPI または Protocol Buffers から型を生成 |
| ローカル環境 | kind または k3d |
| 本番環境 | Oracle Cloud OKE（Always Free。Ampere A1 は合計 2 OCPU・12GB まで） |
| CI | GitHub Actions。変更のあったサービスだけ実行（paths-filter など） |
| CD | GitOps（Argo CD または Flux）。イメージは ghcr.io、タグはコミット SHA |

## 未決定

| 項目 | 候補 | メモ |
|---|---|---|
| バックエンドの言語 | Go / Rust / TypeScript | 1言語にそろえるのが続けやすい |
| 認証サービス | Better Auth（自前）/ WorkOS AuthKit / Clerk / Auth0 / Zitadel | Better Auth は TS 必須・上限なし。WorkOS は 100万 MAU まで無料 |
| API 定義の形式 | OpenAPI / Protocol Buffers | |
| GitOps ツール | Argo CD / Flux | Flux の方が軽い |
| グループの数 | 1つ / 複数（家族用・友人用など） | |
| 家計簿の仕様 | 費目、月次集計、支払者の記録など | |
| AI からの操作 | 自前 MCP サーバーの設計 | |
| モノレポのツール | just / Turborepo / Nx / moonrepo | |
