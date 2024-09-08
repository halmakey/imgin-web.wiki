# imgin-web セットアップ手順

## ローカル環境で実行できるようにする

1. ローカル環境に Node.js 20 をインストールしておく
2. 本リポジトリを `git clone` する
3. `npm install` で依存パッケージをインストール
4. `npx wrangler login` を実行する。ブラウザでログインページが開くのでCloudflareアカウントでログインする
5. `wrangler.toml` を開き2行目 `name = "imgin"` を任意の名前に変更する 例） `name = "imgin-hogehoge"`
6. `npx wrangler `
7. `npm run deploy` を実行して一旦Cloudflare Pagesにデプロイする
  1. tbd
