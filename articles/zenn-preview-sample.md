---
title: "プレビューで試す、表とコードとメッセージ枠"
emoji: "🌱"
type: "tech"
topics: ["zenn", "markdown"]
published: false
---

## まずは一行、書き換えてみよう

この文をObsidianで書き換えて保存し、Zenn CLIのプレビューにも反映されるか確認します。

| 作業 | 使うもの |
| --- | --- |
| 本文を書く | Obsidian |
| 表示を確認する | Zenn CLI |
| 変更を記録する | Git |

## コードにファイル名を付ける

次の例では、言語名の後ろにファイル名を指定しています。プレビューで `hello.js` が表示されるか確認してみてください。

```js:hello.js
const message = "こんにちは、Zenn！"
console.log(message)
```

:::message
この枠はZenn独自の記法です。Obsidianとブラウザで表示を見比べてみましょう。
:::

## 画像を表示する

![Obsidianで編集する原稿をZenn CLIでプレビューする](/images/writing-preview.png)

中央の `article.md` が、左右のツールで共有する原稿です。自分の画像でも試すときは、リポジトリ直下の `images` に保存し、上の画像のファイル名と説明文を書き換えてください。

次はターミナルで `npm run article` を実行し、自分の記事を作ってみましょう。
