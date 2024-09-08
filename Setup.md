## 1. ローカル環境で実行できるようにする

1. ローカル環境に Node.js 20 をインストールしておく
2. 本リポジトリを `git clone` する
3. `npm install` で依存パッケージをインストールする

## 2. Wranglerコマンドを有効化する

1. `npx wrangler login` を実行する。ブラウザでログインページが開くのでCloudflareアカウントでログインする

## 3. Cloudflare上にD1データベースを作る

1. `npx wrangler d1 create imgin-db` を実行してD1データベースを作成する
2. 作成に成功すると `database_id=*****...` を含むwranglerの設定が出力されるのでこれをコピーする
3. `wrangler.toml` の同様の記述箇所 (11-14行目) にペーストする

  <img width="764" alt="d1-copy-paste" src="https://github.com/user-attachments/assets/eef05a94-916a-4b9e-a84e-1fcef5e25632">

4. `npm run migrate:local` でローカル環境のDBでマイグレーションを実行する ※マイグレーションを行うか確認されるのでyキーで処理を最後まで進める
5. `npm run migrate:remote` でリモート環境のDBでもマイグレーションを実行する ※マイグレーションを行うか確認されるのでyキーで処理を最後まで進める

## 4. Cloduflare上にR2バケットを作る

1. `npx wrangler r2 bucket create imgin-data` を実行してR2バケットを作成する
2. ブラウザで [Cloudflare Dashboard](https://dash.cloudflare.com/login) を開き、ログインして作成したバケットの詳細ページを開く

  <img width="714" alt="select-r2-detail" src="https://github.com/user-attachments/assets/b2e654f0-0ccd-450e-8589-f340eaf52030">  

3. バケットのSettingsにてPublic Accessを有効化する

  <img width="764" alt="select-r2-settings" src="https://github.com/user-attachments/assets/aae73db3-c69d-488c-a425-c0a9234a77e8">  

  <img width="775" alt="allow-r2-public-access" src="https://github.com/user-attachments/assets/6f13061a-9d6b-44a6-b930-48db998bd8c5">

4. `Public R2.dev Bucket URL` が表示されるのでこれをコピーする

  <img width="760" alt="copy-public-r2-url" src="https://github.com/user-attachments/assets/2577beb7-6a37-4b37-b7a2-62d5476573e9">

5. `touch .env.local` でenvファイルを作り、1行目にコピーしたURLを `NEXT_PUBLIC_EXPORT_URL=` に続けてペーストする

  <img width="677" alt="set-env" src="https://github.com/user-attachments/assets/401c7a5f-ead4-4198-b3d6-6109149f3bdc">


## 5. Cloudflare Pagesにデプロイする

1. `wrangler.toml` のプロジェクト名（2行目 `name = "imgin"` の部分） を他者と被らない任意の名前に変更する 例） `name = "imgin-hogehoge"`
2. `npm run deploy` を実行してCloudflare Pagesにデプロイする
3. 初回のデプロイ時Cloudflare側に該当のプロジェクトを作成するか確認されるので `Create a new project` を選択する。productionに使用するブランチ名を聞かれるのでそのままEnter
4. 初回のデプロイ時に本番環境として扱うgitブランチを聞かれるので `main` と入力する
5. デプロイに成功するとページのURLが出力されるのでブラウザで開いてみる ※DNS設定が反映されるまで少し時間がかかる

  <img width="587" alt="cloudflare-pages-deploy" src="https://github.com/user-attachments/assets/7b2e12dd-0425-4817-8800-c084d8aee7de">

6. デプロイが完了すると `https://<プロジェクト名>.pages.dev` で IMGin が使えるようになる


## 6. パスワードを設定する

1. `npm run generate:password` を実行するとパスワードが生成され、 `.env.local` に `AUTH_USER_PASSWORD` として書き込まれる
2. `.env.local` を開いて `AUTH_USER_PASSWORD` をコピーしておく
3. `npx wrangler secret put AUTH_USER_PASSWORD` を実行する
4. 2.でコピーしたシークレットの値をペーストして入力する

