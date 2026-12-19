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

次はターミナルで `npm run article` を実行し、自分の記事を作ってみましょう。
