# Zenn Writing Template

Obsidianで原稿を書き、Zenn CLIで表示を確認するテンプレートです。プレビューはローカルのNode.jsか、VS CodeのDev Containersで起動できます。

[**自分のリポジトリを作る**](https://github.com/HirokiChida/zenn-writing-template/generate) · [ZennのGitHub連携ガイド](https://zenn.dev/zenn/articles/connect-to-github) · [Markdown記法](https://zenn.dev/zenn/articles/markdown-guide)

## 最初のプレビューまで

Gitと[Obsidian](https://obsidian.md/)を用意します。クローン後は A・B のどちらかを選んでください。

1. 上の「自分のリポジトリを作る」または **Use this template → Create a new repository** を選びます。下書きを非公開にしたい場合は **Private** を選びます。
2. 作成した自分のリポジトリの **Code** からURLをコピーしてクローンします。次はリポジトリ名が `zenn-content` の例です。`YOUR_NAME` を自分のGitHubユーザー名に置き換えてください。

   ```bash
   git clone https://github.com/YOUR_NAME/zenn-content.git
   cd zenn-content
   ```

### A. ローカルのNode.jsで起動する（実機未検証）

Node.js 24系とnpmがある場合は、リポジトリ直下で次を実行します。DockerとVS Codeは不要です。

```bash
npm ci --ignore-scripts
npm run preview
```

次回からは `npm run preview` だけで起動できます。依存関係を変更したときや、同じ作業フォルダでコンテナとローカルを切り替えるときは、プレビューを停止し、切り替え先で `npm ci --ignore-scripts` を再実行してください。

### B. Dev Containersで起動する（Apple Silicon搭載のMacで確認済み）

[Docker Desktop](https://www.docker.com/products/docker-desktop/)、[VS Code](https://code.visualstudio.com/) と [Dev Containers拡張](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) を用意します。Mac側にNode.jsを入れる必要はありません。

1. Docker Desktopを起動し、VS Codeでクローンしたフォルダを開きます。⌘⇧P で **Dev Containers: Reopen in Container** を選びます。初回はNode.js 24のイメージ取得と依存関係のインストールが完了するまで待ちます。
2. VS Code内のターミナルで次を実行します。

   ```bash
   npm run list
   npm run preview
   ```

### 共通の確認手順

[プレビューを開く](http://127.0.0.1:8000) →「プレビューで試す、表とコードとメッセージ枠」を選びます。終了は Ctrl+C です。

## Obsidianで編集する

「フォルダを保管庫として開く」でクローンしたフォルダ全体を選びます。設定の「エディタ」でライブプレビューを選び、「ファイルとリンク」で「Wikiリンクを使用」をオフにします。保管庫の個人設定はGitの管理対象から除外しています。

[サンプル記事](articles/zenn-preview-sample.md)の最初の一文を編集し、保存してブラウザでも確認してください。表や太字は執筆中に、ファイル名付きコードブロックやメッセージ枠はZenn CLIで確認します。

## 画像を載せる

サンプル記事の「画像を表示する」を開き、ObsidianとZenn CLIが同じ原稿を使う図が表示されるか、Zenn CLIのプレビューで確認します。

1. Obsidianの「設定」→「ファイルとリンク」で、新規添付ファイルの保存先を指定フォルダにし、保管庫直下の `images` を選びます。
2. 画像を貼り付けたら、ソースモードでリンクを確認します。Zennでは先頭のスラッシュを含めて `/images/` から書きます。`![[...]]` や `../images/...` になった場合は、次の形式に直してください。

   ```markdown
   ![Obsidianで編集する原稿をZenn CLIでプレビューする](/images/writing-preview.png)
   ```

3. 自分の画像ではファイル名と説明文を置き換え、プレビューで表示を確認します。下のGit操作では原稿と一緒に画像も追加します（例 `git add images/my-example.png`）。

[Zennの画像配置ルール](https://zenn.dev/zenn/articles/deploy-github-images)に従い、画像は1枚3MB以内の PNG、JPG、JPEG、GIF、WebP を使います。公開してよい画像だけを置いてください。

## 自分の記事を作る

プレビューを起動したまま、プレビューと同じ環境で別のターミナルを開き、リポジトリ直下で実行します。

```bash
npm run article
```

`articles/` に生成されたファイルをObsidianで開きます。先頭のYAMLを確認するにはソースモードが便利です。タイトルは `title` で変更し、Zennへの同期後はファイル名を維持してください。サンプルが不要なら **Zennとの連携前に** 削除し、その変更を自分のリポジトリにコミットしてプッシュします。

## GitHubからZennへ

テンプレートから作成しただけではZennと同期されません。[Zennのダッシュボード](https://zenn.dev/dashboard/deploys)で「リポジトリを連携」を選び、**Only select repositories** で自分の執筆用リポジトリだけを指定します。デプロイ対象ブランチを確認してください。

以下は対象が `main` の例です。Mac側のリポジトリ直下で、ファイル名を実際の原稿名に置き換えます。

```bash
git status --short
git add articles/YOUR_SLUG.md
git diff --cached
```

送るファイルと `published: false` を確認したら、下書きを同期します。

```bash
git commit -m "Add article draft"
git push origin main
```

Zennのデプロイ履歴と下書き一覧を確認します。**一般公開するときだけ** 対象記事の `published` を `true` にして再度コミット・プッシュします。リポジトリがPrivateでもZennで公開した記事は一般に読めます。逆にPublicリポジトリの原稿は下書きでもGitHub上で読めます。

## 困ったとき

| 症状 | 確認すること |
| --- | --- |
| プレビューが開かない | VS Codeの「ポート」タブで8000番に対応するローカルアドレスを開きます。 |
| zenn が見つからない | プレビューを起動する環境のリポジトリ直下で `npm ci --ignore-scripts` を実行します。 |
| 設定変更が反映されない | Dev Containers: Rebuild Container を実行します。 |
| 記事がZennに現れない | push先のブランチ、記事の配置、Zennのデプロイ履歴を確認します。 |

## ライセンス

テンプレートは [MIT License](LICENSE) で配布しています。
