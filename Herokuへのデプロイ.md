

#### 1. herokuアプリアカウントを作成

https://dashboard.heroku.com/

#### 2. heroku cliをインストール

https://devcenter.heroku.com/articles/heroku-cli

```bash
# macの場合
$ brew tap heroku/brew && brew install heroku
$ heroku -v # インストールされたか確認
```

#### 4. heroku cliをclear dbアドオンを追加(MySQLをインストール) インストール

[ClearDB MySQL](https://devcenter.heroku.com/articles/cleardb)
[えっ…HerokuでMySQL使えるの…？](https://qiita.com/koukidesu/items/2115a50569e6519832da)

```bash
# Heroku AppにMySQLアドオンを追加
heroku addons:create cleardb
```

```bash
# データベースの接続情報を取得
heroku config | grep CLEARDB_DATABASE_URL
```

#### 5. heroku cliで環境変数を設定
#### 6. Procfile（アプリを起動するためのファイル）を追加
#### 7. テスト