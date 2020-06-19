## エンドポイント

**※ /auth配下以外ののエンドポイントは必ず認証（ログイン）を挟むようにしてください。**

### auth

| NO | METHOD | PATH | 説明 | 備考 |
| --- | ------ | ------ | ----- | --- |
| 1  | POST    | /auth/signup | ユーザ作成用 | |
| 2  | POST    | /auth/login | 認証用 | |

#### パラメータ

- /auth/signup

```json
{
  "user":  {
    "loginId": "hoge@example.com",
    "name": "hoge",
    "iconUrl": "http://localhost",
    "password": "password"
  }
}
```

- /auth/login

```json
{
    "loginId": "hoge@example.com",
    "password": "password"
}
```

#### /auth/login


### user

| NO | METHOD | PATH | 説明 | 備考 |
| --- | ------ | ------ | ----- | ---- |
| 1  | GET | /user | ユーザ詳細情報 | |
| 2 | POST | /user | ユーザ登録 | |
| 3 | PATCH | /user | ユーザ情報更新 | |
| 4 | DELETE | /user | ユーザ削除 | |
| 5 | GET | /user/posts | ユーザの投稿一覧 | ※カテゴリの情報も一緒に返す, ステータスをクエリパラメータで絞り込み |

### posts

| NO | METHOD | PATH | 説明 | 備考 |
| --- | ------ | ------ | ----- | ---- |
| 1 | GET | /posts | 記事一覧 | ※カテゴリの情報も一緒に返す,ステータスをクエリパラメータで絞り込み |
| 2 | GET | /posts/:id | 記事詳細 | ※カテゴリの情報も一緒に返す |
| 3 | POST | /posts | 記事作成 |  |
| 4 | PATCH | /posts/:id | 記事更新 | |
| 5 | DELETE | /posts/:id | 記事削除 | |

