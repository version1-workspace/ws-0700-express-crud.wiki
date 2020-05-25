## エンドポイント

#### auth

| NO | METHOD | PATH | 説明 | 備考 |
| --- | ------ | ------ | ----- | --- |
| 1  | POST    | /auth/signup | ユーザ作成用 | |
| 2  | POST    | /auth/login | 認証用 | |


#### user

| NO | METHOD | PATH | 説明 | |
| --- | ------ | ------ | ----- | ---- |
| 1  | GET | /user | ユーザ詳細情報 | |
| 2 | POST | /user | ユーザ登録 | |
| 3 | PATCH | /user | ユーザ情報更新 | |
| 4 | DELETE | /user | ユーザ削除 | |
| 5 | GET | /user/posts | ユーザの投稿一覧 | ※カテゴリの情報も一緒に返す, ステータスをクエリパラメータで絞り込み |

#### posts

| NO | METHOD | PATH | 説明 | |
| --- | ------ | ------ | ----- | ---- |
| 1 | GET | /posts | 記事一覧 | ※カテゴリの情報も一緒に返す, ステータスをクエリパラメータで絞り込み |
| 2 | GET | /posts/:id | 記事詳細 | ※カテゴリの情報も一緒に返す |
| 3 | POST | /posts | 記事作成 |  |
| 4 | PATCH | /posts/:id | 記事更新 | |
| 5 | DELETE | /posts/:id | 記事削除 | |


## テーブル

#### users

| NAME | TYPE | NOT NULL | DEFAULT | FORIGN KEY | MEMO |
| --- | ------ | ------ | ----- | ----- |----- |
| id | integer | true | - |  - | |
| loginId | integer | true | - | - | |
| authorize_token | integer | true | - | - | |
| name | varchar(255) | false | - |  - ||
| iconUrl | text | true | - |  - ||
| createdAt | datetime | true | - | - | |
| updatedAt | datetime | true | - |  - ||

#### posts

| NAME | TYPE | NOT NULL |  DEFAULT | FORIGN KEY | MEMO |
| --- | ------ | ------ | ----- | ----- |----- |
| id | integer | true | - |  - ||
| userId | integer | true | - |  to users.id |  |
| title | varchar(255) | true | - | - |  |
| body | text | true | - |  - | |
| status | integer | true | 0 |   - | |
| createdAt | datetime | true | - |  - | |
| updatedAt | datetime | true | - |  - | |

#### post_categories

| NAME | TYPE | NOT NULL |  DEFAULT | FORIGN KEY | MEMO |
| --- | ------ | ------ | ----- | ----- |----- |
| id | integer | true | - | |
| postId | integer | true | - | to users.id | |
| categoryId | integer | true | - | to categories.id | |
| createdAt | datetime | true | - |  - | |
| updatedAt | datetime | true | - |  - | |


#### categories

| NAME | TYPE | NOT NULL |  DEFAULT | FORIGN KEY | MEMO |
| --- | ------ | ------ | ----- | ----- | ----- |
| id | integer | true | - |  - | |
| key | varchar(255) | true |  - |  to users.id |  |
| name | varchar(255) | true | - |  - | |
| createdAt | datetime | true | - |  - | |
| updatedAt | datetime | true | - |  - | |


### マスタ


#### post ステータス

| key | value |
| ----- | ---- |
| 0 | 下書き |
| 100 | 公開 |
| 200 | 非公開 |

#### カテゴリ

| key | value |
| ----- | ---- |
| programming | プログラミング |
| career | キャリア |
| hobby | 趣味 |

