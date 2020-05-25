
## Dockerドキュメント

## Docker上のMySQL構築手順

```bash
// MySQLコンテナを起動
$ docker run -d -v $PWD/data:/var/lib/mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password mysql-ja
// Databaseに接続
$ mysql -h 127.0.0.1 -u root -ppassword
```

## データベースの概念理解

参考ドキュメント

## コマンドラインでSQL操作

### データベースの作成

### テーブルの作成

### テーブルの削除

### データの検索

### データの挿入

### データの更新

### データの削除

### データのダンプ

### データベースのリストア

## GUIでのSQL操作

cuiでおこなったことと同等の操作を行う