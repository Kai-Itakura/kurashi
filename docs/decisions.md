# 決定事項と未決事項

最終更新：2026-12-11

決定の記録は [docs/adr/](adr/)、CI/CD の設計案は [docs/ci-cd.md](ci-cd.md)。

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
| バックエンドの言語 | Go / Rust / TypeScript | 1言語にそろえるのが続けやすい（UI だけ TS）。Go：マイクロサービスの定番、軽いバイナリ、起動が速い、迷ったらこれ／Rust：型が強く速いがコンパイルが遅い（ユーザーは Rust のリポジトリを持っている）／TypeScript：UI と型を共有できモノレポが最も楽。Better Auth を選ぶなら認証サービスは TS になる |
| 認証サービス | Better Auth（自前）/ WorkOS AuthKit / Clerk / Auth0 / Firebase・Supabase Auth / Zitadel / Pocket ID / Authelia | ユーザーの関心が高いのは Better Auth（TS 必須、無料で上限なし、学習目的で Kubernetes に置くならちょうどいい題材）。候補ごとの無料枠と制約は下の「認証サービスの候補」（2026-11〜12 時点）を参照 |
| API 定義の形式 | OpenAPI / Protocol Buffers | |
| GitOps ツール | Argo CD / Flux | Flux の方が軽い |
| グループの数 | 1つ / 複数（家族用・友人用など） | |
| 家計簿の仕様 | 費目、月次集計、支払者の記録など | |
| AI からの操作 | 自前 MCP サーバーの設計 | |
| モノレポのツール | just / Turborepo / Nx / moonrepo | |

### 認証サービスの候補（2026-11〜12 時点）

無料枠は変わりやすいので、決める前に調べ直すこと。

| 候補 | 種類 | 無料枠など |
|---|---|---|
| Better Auth | TS ライブラリ（自前運用） | 無料・上限なし。JWT プラグインで JWKS、Organization プラグインで組織とロールを JWT に入れられる。OAuth 2.1 Provider プラグインで OIDC プロバイダーにもなれる。認証サービスは TS で書く必要あり。運用（メール送信、バックアップ、更新）は自分 |
| WorkOS AuthKit | 外部サービス | 100万 MAU まで無料。組織・ロール・MFA・パスキー込み |
| Clerk | 外部サービス | 5万 MRU まで無料（2026-02-05 に1万から拡大） |
| Auth0 | 外部サービス | 2.5万 MAU まで無料。無料プランは組織5つ・管理者3人まで |
| Firebase Auth / Supabase Auth | 外部サービス | 5万 MAU まで無料。Firebase の Spark プランは Identity Platform 利用時に1日 3,000 アクティブユーザーまで |
| Zitadel | 自前ホスティングの IdP | Go 製、PostgreSQL が必要、AGPL。グループ管理や Google 連携まで揃う |
| Pocket ID | 自前ホスティングの IdP | 非常に軽いがパスキー専用 |
| Authelia | 自前ホスティング | 軽いがユーザーはファイルか LDAP のみ。自分で登録する使い方に不向き |
| Authentik / Keycloak | 自前ホスティングの IdP | 重い（Authentik は 2GB RAM 以上、Keycloak は Java）。無料枠のクラスタには不向き |

どれを選んでも、認証と認可の分担は [ADR 0003](adr/0003-auth-responsibility-split.md) のとおりとする。
Google の OIDC を直接使わない理由は [ADR 0004](adr/0004-no-direct-google-oidc.md)。
