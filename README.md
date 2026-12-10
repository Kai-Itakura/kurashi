# kurashi

ToDo・家計簿・買い物リストを1つにまとめて管理する、暮らしのためのアプリ。
家族や友人と共有でき、AI（Claude など）からも操作できることを目指す。

> 現在は設計段階。コードはまだない。決定事項と未決事項は [docs/decisions.md](docs/decisions.md) を参照。

## 機能とデータの空間

| 機能 | 空間 |
|---|---|
| ToDo | 個人 |
| 家計簿 | グループ |
| 買い物リスト | 共有（グループ）と個人の両方 |

## アーキテクチャ（予定）

- 機能ごとに分けたマイクロサービス構成
- Kubernetes 上で動かす
- 認証は専用の認証サービス（OIDC / JWT）に任せ、各サービスは JWT の検証と認可だけを行う
- サービス間の API は OpenAPI または Protocol Buffers で定義し、型を自動生成する
- AI からの操作は MCP サーバー経由（予定）

```
kurashi/
  services/
    todo/
    budget/
    shopping/
    auth/
  apps/
    web/          # フロントエンド
  packages/       # 共通ライブラリ・型
  proto/          # API 定義（または openapi/）
  infra/
    k8s/          # Kustomize / Helm マニフェスト、Argo CD 定義
  docs/
```

## 開発の進め方

- モノレポ。UI もこのリポジトリに入れる
- コーディングエージェントは Claude Code + [pstack](https://github.com/michael-denyer/pstack-claude)。エージェント向けのルールは [CLAUDE.md](CLAUDE.md)
- 変更は worktree → PR → CI → main マージの流れ
- デプロイは GitOps（Argo CD または Flux）。CI はイメージのビルドとマニフェストのタグ更新まで

## 環境（予定）

| 用途 | 環境 |
|---|---|
| ローカル開発 | kind または k3d |
| 本番 | Oracle Cloud OKE（Always Free、Arm / arm64） |
| コンテナレジストリ | GitHub Container Registry（ghcr.io） |
| CI | GitHub Actions |
