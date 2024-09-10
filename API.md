# API設計
| メソッド | エンドポイント | 機能 | その他 |
| ---- | ---- | ---- | ---- |
| GET | /users?page=2&limit=20 | (ページ数と上限数で指定した) ユーザーの自己紹介情報を取得する |  |
| POST | /users | ユーザーの自己紹介情報を作成・更新する | bodyにuser_name, introduction, icon_num (github_url, x_urlは任意) を含める |
| GET | /products?page=2&limit=20 | (ページ数と上限数で指定した) 自信のある成果物情報を取得する |  |
| POST | /products | 自信のある成果物情報を作成・更新する | bodyにuser_name, url, description, icon_num を含める |


# DB設計
