# 引き継ぎメモ（一時ファイル）

> **この文書は一時的なもの。** claude.ai での設計相談（2026-11-26〜12-11）の結論を Claude Code に引き継ぐために作った。
> 読んだエージェントは、最初の作業として「移行手順」に従って内容を恒久的な場所へ移し、このファイルを削除する PR を出すこと。

## 移行手順

1. 「比較と結論」の各項目 → `docs/adr/NNNN-<題名>.md`（決定ごとに1ファイル）。未決定の項目は ADR にせず、docs/decisions.md の「未決定」の表のメモ欄に要点を足す
2. 「CI/CD の設計案」 → `docs/ci-cd.md`
3. 「次にやること」 → GitHub Issue（1項目1 Issue）。Issue を作れない場合は docs/decisions.md の末尾に「TODO」として残し、ユーザーに伝える
4. このファイルを削除する
5. 1〜4 を1つの PR にまとめる。docs 以外のファイルは変更しない

数字や料金は調べた日付つきで移すこと。外部サービスの無料枠は変わりやすい。

## 比較と結論

### アプリを自作する理由
既存サービスでは Notion（無料プラン、公式 MCP あり）が最も近かった。ただし Free ワークスペースはメンバー2人以上で累計 1,000 ブロック制限があり、2026-09-08 から API の書き込みにも適用された。共有前提だと厳しいため自作にした。Claude のアーティファクト（db 機能）も検討したが、ログインが Claude アカウント前提で、自前の OIDC を入れられないため見送った。

### リポジトリ構成：モノレポ
個人開発ではモノレポが楽（共通コード、API とその利用側の同時変更、CI 設定が1か所）。UI（apps/web）も含める。言語が混在してもよい。型は OpenAPI / Protocol Buffers から各言語へ生成して共有する。リポジトリを分けるのは、担当や権限、リリース周期がサービスごとに大きく違う場合だけ。

### 認証と認可の分担
- 認証サービス：ログイン、トークン発行、ユーザーとグループの管理
- 各サービス：JWT の検証（JWKS の公開鍵でローカルに検証）と認可
- 検証はゲートウェイ（Traefik / Envoy）か共通ライブラリ（packages/auth）に寄せる
- 認可の例：ToDo は持ち主 ID の一致、家計簿はグループのメンバーかとロール、買い物リストは個人なら持ち主、共有ならメンバー
- 一覧 API も必ず見てよいデータに絞る（`WHERE group_id IN (...)`）
- グループの所属はトークンに入れると反映が遅れる。招待や脱退が多いならサービス側（またはグループサービス）で管理する
- 複雑になったら OpenFGA などへの切り出しを検討

### Google の OIDC を直接使わない理由
無料で使えるが、ID トークンに独自のクレーム（グループなど）を入れられない。ID トークンは API のアクセストークン向けではない。ログイン手段が Google だけになる。認証サービスの「Google でログイン」機能として使うのがよい。Google を使う場合、OAuth 同意画面が「テスト」状態だと登録したテストユーザーしかログインできない。

### 認証サービスの候補（未決定。2026-11〜12 時点の情報）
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

ユーザーの関心が高かったのは Better Auth。学習目的で Kubernetes に置くならちょうどいい題材、という話になっている。

### バックエンドの言語（未決定）
- Go：マイクロサービスの定番。軽いバイナリ、起動が速い。迷ったらこれ
- Rust：型が強く速い。コンパイルが遅い。ユーザーは Rust のリポジトリを持っている
- TypeScript：UI と型を共有でき、モノレポが最も楽。Better Auth を使うなら認証サービスは TS になる
- バックエンドは1言語にそろえ、UI だけ TS にするのが続けやすい

### Kubernetes の環境
- 無料で続けられるのは実質 Oracle Cloud（OKE）のみ。OKE の基本クラスタは無料、ワーカーは Always Free の Ampere A1（Arm）
- **2026 年に A1 の無料枠が合計 2 OCPU・12GB に半減した**（以前の「4 OCPU・24GB」は古い）。超えると全 A1 インスタンスが無効化され、30日後に削除される
- 人気リージョンでは A1 の空きがないことがある。登録にクレジットカードが必要
- GKE はゾーン／Autopilot クラスタ1つの管理料が無料だがノード代は有料。AKS もコントロールプレーンは無料、ノードは有料
- ローカル開発は kind または k3d

### マイクロサービスについての注意
通信、デプロイ、障害対応の手間が増える。ユーザーはマイクロサービスで進めると決めている。運用が重くなったらモジュラーモノリスへの寄せも選択肢として伝えてある。

## CI/CD の設計案

- **CI（PR）**：`dorny/paths-filter` で変更のあったサービスを判定し、matrix でサービスごとに Lint・テスト。`packages/` や `proto/` が変わったら依存する全サービスを対象にする。Turborepo / Nx / moonrepo の affected 機能でもよい
- **ビルド（main）**：変更のあったサービスだけイメージをビルドして ghcr.io に push。`platforms: linux/arm64`（QEMU か Arm ランナー）。タグはコミット SHA。`cache-from/cache-to: type=gha`
- **CD**：GitOps。CI は `infra/k8s/<service>/` のイメージタグを `kustomize edit set image` で更新してコミットするだけ。クラスタ内の Argo CD（または軽い Flux）が反映する。Actions にクラスタの認証情報を渡さない。戻すときは `git revert`
- **ブランチ保護**：matrix のジョブはスキップされうるので、全ジョブの結果をまとめる `ci-ok` ジョブを必須チェックにする
- **秘密情報**：Sealed Secrets または External Secrets
- **環境**：最初は本番のみ。必要になったら同じクラスタに staging Namespace
- ワークフロー：`ci.yml`（PR）、`release.yml`（main）

## 開発スタイル：pstack

- Lauren Tan（poteto）の Cursor 向けスキル集。Claude Code ではコミュニティ移植版 `michael-denyer/pstack-claude` を使う（公式ではない。サードパーティのマーケットプレイスは自動更新がオフ）
- 入れ方：`/plugin marketplace add michael-denyer/pstack-claude` → `/plugin install pstack@pstack-claude`
- worktree で作業して PR を出す流れ、「Prove It Works」の検証、取り消せない操作の前で止まる点がこのリポジトリの方針と合う
- 注意：ユーザーは Matt Pocock 氏のスキル（tdd、code-review など）も入れており、似たスキルが重なる。`swarm` / `arena` / `interrogate` はトークン消費が大きい。導入前にプラグインの中身（特に `automate-me`）を確認するよう伝えてある
- CLAUDE.md のコマンド表は言語が決まったら埋める

## 次にやること

1. このファイルの内容を移して削除する PR（上の「移行手順」）
2. バックエンドの言語を決める
3. 認証サービスを決める
4. API 定義の形式（OpenAPI / Protocol Buffers）を決める
5. 家計簿の仕様（費目、月次集計、支払者の記録など）とグループの数（1つか複数か）を決める
6. モノレポの雛形（ディレクトリ、justfile、CLAUDE.md のコマンド表）を作る
7. CI（ci.yml）を作る
8. ローカルの kind / k3d で1サービスを動かす
9. AI から操作するための MCP サーバーを設計する
