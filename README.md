# AI Pulse

AI最新情報トラッカーです。公開URLで使うには、ローカルURLではなくホスティングサービスへデプロイします。

## 重要

`http://127.0.0.1:4173/app` はこのパソコン専用の確認URLです。スマホや購入者に送っても開けません。

無料でまず公開する場合は GitHub Pages が一番簡単です。`docs` フォルダを公開元にすると、発行された `https://...github.io/.../` のURLを共有できます。

## ログイン

初期パスワードは `research0123` です。

公開時は環境変数 `APP_PASSWORD` を設定すると、コードを変えずにパスワードを変更できます。

## GitHub Pagesで無料公開する手順

1. このフォルダの中身をGitHubリポジトリにアップロードします。
2. GitHubのリポジトリ画面で `Settings` を開きます。
3. 左メニューの `Pages` を開きます。
4. `Build and deployment` の `Source` を `Deploy from a branch` にします。
5. `Branch` を `main`、フォルダを `/docs` にして `Save` します。
6. 数分後に `https://ユーザー名.github.io/リポジトリ名/` のURLが発行されます。
7. Squareの購入後リダイレクト先には、そのGitHub PagesのURLを入れます。

## Renderで公開する手順

1. このフォルダをGitHubリポジトリにアップロードします。
2. Renderで「New Web Service」を作成します。
3. リポジトリを選びます。
4. Build Command は `npm install`、Start Command は `npm start` にします。
5. Environment に `APP_PASSWORD=research0123` を設定します。
6. デプロイ後に発行される `https://...onrender.com` のURLを購入者へ共有します。

## ローカル確認

```bash
npm start
```

開くURL:

```text
http://127.0.0.1:4173/
```
