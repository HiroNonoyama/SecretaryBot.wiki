# 概要
TODOリスト管理bot
Flask
Python
Mongoでできる？

# 機能
1. 初期の表示(フォーマットの表示)
2. "登録", "削除", "一覧"で処理を分岐


## 登録
- 登録の仕方

## リスト
- 未終了のアイテムを一覧表示?
- 全アイテムを一覧表示?
- 今日のアイテムを一覧表示?

## アーカイブ
- 消し方

# モデル
## Item
- Title
- Description
- DeadLine
- IsArchived
- UserId
- CreatedAt
- ModifiedAt
- ArchivedAt

## User
- Id

# 対話的処理
のちのち実装方法をリサーチします。 堤

# 非同期処理
[大量リクエストに備えて Qiita](http://qiita.com/yoichiro@github/items/6d4c7309210af20a5c8f)
- 非同期処理を何らかしらのQueueに渡す
- 一旦LINE serverに200を返す
- ユーザーへのメッセージの送信は非同期側で行う
- 複数メッセージが含まれたjsonの扱い