# 0007. 開発スタイルは Claude Code + pstack

- 状態：決定（プラグイン導入前の確認事項あり）
- 記録日：2026-12-10（claude.ai での設計相談 2026-11-26〜12-11 の結論を移したもの）

## 文脈

コーディングエージェントでの開発を前提にするため、進め方のルールをスキル集として入れることを検討した。

## 決定

Claude Code に pstack を入れて使う。pstack は Lauren Tan（poteto）氏の Cursor 向けスキル集で、
Claude Code ではコミュニティ移植版 `michael-denyer/pstack-claude` を使う（公式ではない）。

入れ方：

```
/plugin marketplace add michael-denyer/pstack-claude
/plugin install pstack@pstack-claude
```

## 理由

- worktree で作業して PR を出す流れ、「Prove It Works」の検証、取り消せない操作の前で止まる点が、このリポジトリの方針（CLAUDE.md）と合っている

## 影響・注意

- サードパーティのマーケットプレイスは自動更新がオフ
- ユーザーは Matt Pocock 氏のスキル（tdd、code-review など）も入れており、似たスキルが重なる
- `swarm` / `arena` / `interrogate` はトークン消費が大きい
- 導入前にプラグインの中身（特に `automate-me`）を確認する
- CLAUDE.md のコマンド表は、バックエンドの言語が決まったら埋める
