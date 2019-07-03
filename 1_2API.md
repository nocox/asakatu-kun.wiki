## APIのエンドポイントについて

APIのエンドポイントとモックサーバをここで作成しています。

https://app.swaggerhub.com/apis/projectormato/asakatu-kun/1.0.0

### User関連
* ``/user/{userId}:`` GET ... ユーザの詳細  
ex)
```
{
  "status": 200,
  "data": {
    "userId": 1,
    "user_name": "asakatu-kun",
    "email": "asa@gmail.com",
    "passeord": 123456789,
    "display_name": "朝活くん",
    "image_path": "https://avatars0.githubusercontent.com/u/50159106",
    "created_event": true
  }
}
```


### Event関連
* ``/events:`` GET ... イベントの一覧

  
