## エンドポイント

#### user

| NO | METHOD | PATH | 説明 |
| --- | ------ | ------ | ----- |
| 1  | POST    | /user/auth | 認証用 |
| 2  | GET | /user | ユーザ詳細情報 |
| 3 | POST | /user | ユーザ登録 |
| 4 | PATCH | /user | ユーザ情報更新 |
| 5 | DELETE | /user | ユーザ削除 |

#### blog

| NO | METHOD | PATH | 説明 |
| --- | ------ | ------ | ----- |
| 1 | GET | /blog/articles | 記事一覧 |
| 2 | GET | /blog/articles/:id | 記事詳細 |
| 3 | POST | /blog/articles | 記事作成 |
| 4 | PATCH | /blog/articles/:id | 記事更新 |
| 5 | DELETE | /blog/articles/:id | 記事削除 |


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

#### blogs

| NAME | TYPE | NOT NULL |  DEFAULT | FORIGN KEY | MEMO |
| --- | ------ | ------ | ----- | ----- |----- |
| id | integer | true | - |  - ||
| userId | integer | true | - |  to users.id |  |
| title | varchar(255) | true | - | - |  |
| body | text | true | - |  - | |
| status | integer | true | 0 |   - | |
| createdAt | datetime | true | - |  - | |
| updatedAt | datetime | true | - |  - | |

#### user_categories

| NAME | TYPE | NOT NULL |  DEFAULT | FORIGN KEY | MEMO |
| --- | ------ | ------ | ----- | ----- |----- |
| id | integer | true | - | |
| userId | integer | true | - | to users.id | |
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


#### blog ステータス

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

