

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

```
heroku addons:create cleardb:ignite
```
#### 5. heroku cliで環境変数を設定
#### 6. Procfile（アプリを起動するためのファイル）を追加
#### 7. テスト