# CI/CD の設計案

> 設計案。まだ実装していない。前提は [docs/adr/0002-monorepo.md](adr/0002-monorepo.md)（モノレポ）と
> [docs/adr/0005-kubernetes-environment.md](adr/0005-kubernetes-environment.md)（OKE / arm64）。
> 記録日：2026-12-10（claude.ai での設計相談 2026-11-26〜12-11 の結論を移したもの）

ワークフローは2つ：`ci.yml`（PR）と `release.yml`（main）。

## CI（PR）

- `dorny/paths-filter` で変更のあったサービスを判定し、matrix でサービスごとに Lint・テストを動かす
- `packages/` や `proto/` が変わったら、依存する全サービスを対象にする
- Turborepo / Nx / moonrepo の affected 機能で代替してもよい（モノレポのツールは未決定）

## ビルド（main）

- 変更のあったサービスだけイメージをビルドして ghcr.io に push する
- `platforms: linux/arm64`（QEMU か Arm ランナー）。本番ノードが Arm のため
- タグはコミット SHA
- `cache-from` / `cache-to: type=gha`

## CD

GitOps。

- CI がやるのは `infra/k8s/<service>/` のイメージタグを `kustomize edit set image` で更新してコミットするまで
- クラスタ内の Argo CD（または軽い Flux）がそれを反映する
- **GitHub Actions にクラスタの認証情報を渡さない**
- 戻すときは `git revert`

## ブランチ保護

matrix のジョブはスキップされうるので、全ジョブの結果をまとめる `ci-ok` ジョブを作り、
それを必須チェックにする。

## 秘密情報

Sealed Secrets または External Secrets を使う。シークレットはコミットしない。

## 環境

最初は本番のみ。必要になったら同じクラスタに staging Namespace を足す。
