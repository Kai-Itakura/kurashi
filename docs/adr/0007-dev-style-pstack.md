# 0007. 開発スタイルは Claude Code + pstack

- 状態：決定（プラグイン導入前の確認事項あり）
- 記録日：2026-12-10（claude.ai での設計相談 2026-11-26〜12-11 の結論を移したもの）

## 文脈

コーディングエージェントでの開発を前提にするため、進め方のルールをスキル集として入れることを検討した。

## 決定

Claude Code に pstack を入れて使う。pstack は Lauren Tan（poteto）氏のスキル集で、
上流は `cursor/plugins` の `pstack`（2026-12-10 時点で v0.15.51）。

使うのは自分のフォーク `Kai-Itakura/plugins`（マーケットプレイス名 `kai-plugins`）。
日本語のスキルを足してあるため、上流や他の移植版ではなくこれを使う。

```
/plugin marketplace add Kai-Itakura/plugins
/plugin install pstack@kai-plugins
```

## 理由

- worktree で作業して PR を出す流れ、「Prove It Works」の検証、取り消せない操作の前で止まる点が、このリポジトリの方針（CLAUDE.md）と合っている
- このリポジトリの文書は日本語で書くので、フォークに入れた日本語スキルがそのまま効く

## フォークで足した日本語スキル

| スキル | 内容 |
|---|---|
| `unslop-ja` | 日本語・英語の文章から AI っぽい言い回しを取り除く |
| `technical-writing-ja` | 日本語の技術文書の基準（Diátaxis、一文一義、表記の統一） |
| `bro-ja` | 直前の返答を、専門用語を使わない平易な日本語で言い直す |

この3つは `disable-model-invocation: false` にしてあり、エージェントが自分の判断でも呼べる
（英語版の `unslop` / `technical-writing` / `bro` は `true` のままで、`/コマンド` のときだけ動く）。

## 影響・注意

- フォークなので、上流 `cursor/plugins` の更新は自分で取り込む
- サードパーティのマーケットプレイスは自動更新がオフ
- Matt Pocock 氏のスキル（tdd、code-review など）も入れており、似たスキルが重なる
- `swarm` / `arena` / `interrogate` はトークン消費が大きい
- `automate-me` の中身は導入前に確認する
- CLAUDE.md のコマンド表は、バックエンドの言語が決まったら埋める
