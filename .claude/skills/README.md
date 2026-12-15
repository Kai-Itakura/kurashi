# このディレクトリのスキル

日本語の文章を書くためのスキル。pstack の日本語版プラグイン `pstack-ja` から**コピー**して置いている。
プロジェクトのスキルなので、このリポジトリのセッションで自動的に読まれる
（クラウドのセッションも含む。clone の一部として入る）。

| スキル | 内容 |
|---|---|
| `unslop-ja` | 日本語・英語の文章から AI っぽい言い回しを取り除く |
| `technical-writing-ja` | 日本語の技術文書の基準（Diátaxis、一文一義、表記の統一） |
| `bro-ja` | 直前の返答を、専門用語を使わない平易な日本語で言い直す |

## 出どころ

- リポジトリ：`Kai-Itakura/plugins`（マーケットプレイス名 `kai-plugins`）
- プラグイン：`pstack-ja`（pstack 本体とは別。本体は本家 `cursor/plugins` から入れる）
- 取得元のパス：`pstack-ja/skills/<name>/SKILL.md`
- コピー時のコミット：`14871ef2ec04bc467a836b11b5977e259965d463`（2026-12-15）

SKILL.md は一字も変えていない。上流を取り込むときは、同じパスから上書きして差分を見る。

```sh
# 更新の取り込み（PLUGINS は Kai-Itakura/plugins の clone 先）
for s in unslop-ja technical-writing-ja bro-ja; do
  cp "$PLUGINS/pstack-ja/skills/$s/SKILL.md" ".claude/skills/$s/SKILL.md"
done
```

取り込んだら、このファイルのコミット SHA も更新する。

## 自動では更新されない

コピーなので、上流が変わっても追従しない。手で取り込む。
お手元の PC で `claude plugin install pstack-ja@kai-plugins` を使う場合は
`claude plugin update pstack-ja@kai-plugins` で更新できるが、
`kai-plugins` は第三者のマーケットプレイスなので自動更新は既定でオフ。

## pstack 本体は入れていない

`unslop-ja` と `technical-writing-ja` の本文は、英語版スキルを `/pstack:unslop`、
`/pstack:technical-writing` という名前で参照している。これは pstack 本体のスキルで、
このリポジトリには入れていない。日本語の文章を書く分には、この3つだけで足りる。

英語版が必要なら、お手元の PC で本家から入れる。

```sh
claude plugin marketplace add cursor/plugins
claude plugin install pstack@cursor-plugins
```
