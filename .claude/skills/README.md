# このディレクトリのスキル

日本語の文章を書くためのスキル。pstack から**コピー**して置いている。
プロジェクトのスキルなので、このリポジトリのセッションで自動的に読まれる
（クラウドのセッションも含む。clone の一部として入る）。

| スキル | 内容 |
|---|---|
| `unslop-ja` | 日本語・英語の文章から AI っぽい言い回しを取り除く |
| `technical-writing-ja` | 日本語の技術文書の基準（Diátaxis、一文一義、表記の統一） |
| `bro-ja` | 直前の返答を、専門用語を使わない平易な日本語で言い直す |

## 出どころ

- リポジトリ：`Kai-Itakura/plugins`（`cursor/plugins` のフォーク。マーケットプレイス名 `kai-plugins`）
- 取得元のパス：`harness/pstack/claude-code/skills/<name>/SKILL.md`
- コピー時のコミット：`ea37c6b2a9028cf18986b6478174f845c05a6e0d`（2026-12-10）

SKILL.md は一字も変えていない。上流を取り込むときは、同じパスから上書きして差分を見る。

```sh
# 更新の取り込み（PLUGINS は Kai-Itakura/plugins の clone 先）
for s in unslop-ja technical-writing-ja bro-ja; do
  cp "$PLUGINS/harness/pstack/claude-code/skills/$s/SKILL.md" ".claude/skills/$s/SKILL.md"
done
```

取り込んだら、このファイルのコミット SHA も更新する。

## 自動では更新されない

コピーなので、上流が変わっても追従しない。手で取り込む。
お手元の PC で `/plugin install pstack@kai-plugins` を使う場合は
`claude plugin update pstack@kai-plugins` で更新できるが、
`kai-plugins` は第三者のマーケットプレイスなので自動更新は既定でオフ。

## 入れていないスキル

コピーした3つは、pstack の英語版スキルを参照する行を含む。参照先はこのリポジトリには入れていない。

- `unslop-ja`：英語の文章を直すときの `../unslop/SKILL.md`
- `technical-writing-ja`：英語で書くときの `../technical-writing/SKILL.md`

日本語の文章を書く分には、3つだけで足りる。英語版が必要になったら `kai-plugins` から
`pstack` を入れるか、同じやり方でコピーする。
`technical-writing` は pstack の `docs/harness/claude-code.md` も参照する点に注意。
