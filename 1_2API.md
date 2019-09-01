## APIのエンドポイントについて

APIのモックサーバがここにあります。

https://app.swaggerhub.com/apis/projectormato/asakatu-kun/1.0.0

モックサーバの作成に慣れておらず、一部正しいjsonが返せていないものが存在します。  
その場合は、このWikiに書いてある`ex)`を参考にしてテストしてください。

### 基本の形(jsonが1つの場合、ユーザの詳細とか)
```
{
  "status":HTTP レスポンスステータスコード,
  "data": {
    "key": value,
    "key": value,
    ...
  }
}
```

### 基本の形(jsonが複数の場合、ユーザの一覧とか)
```
{
  "status":HTTP レスポンスステータスコード,
  "data": {
    {
      "key": value,
      "key": value,
    ...
    },
    {
      "key": value,
      "key": value,
    ...
    },
    ...
  }
}
```

### User関連
* ``/user/{userId}`` GET ... ユーザの詳細  
モックは、どんなuserIdでもuserId1が返ってきます  
ex)
```
{
  "status": 200,
  "data": {
    "userId": 1,
    "userName": "asakatu-kun",
    "email": "asa@gmail.com",
    "displayName": "朝活くん",
    "imagePath": "https://avatars0.githubusercontent.com/u/50159106",
    "createdEvent": true
  }
}
```

PUTで更新、DELETEで削除できます。(モックは生えてません)

* ログイン周り  

* ``/user_registration`` POST ... ユーザ登録

投げる例)
```
curl -X POST -H "Content-Type: application/json" -d '{"username":"user1", "password":"password", "displayName":"abc", "email":"user1@user.com", "passwordConfirm":"password"}' -i localhost:8080/user_registration
```

返ってくる例)
```
{
  "data":{
    "message":"success",
    "username":"tester7"
  },
  "status":200
}
```

* ``/login`` POST ... ユーザログイン

投げる例)
```
curl -i -c cookie.txt -X POST -H "Content-Type: application/x-www-form-urlencoded" -d "username=user1" -d "password=password" "http://localhost:8080/login"
```
以後は
```
curl -i -b cookie.txt "http://localhost:8080/events
```
みたいな感じでcookieを使ってアクセス出来る

### Event関連
* ``/events`` GET ... イベントの一覧  
モックは、上手く返せてないです  
ユーザの情報もPostして、参加未参加のListを返す。ユーザの情報の持ち方が未定のため具体的なリクエスト方法は未定  
ex)
```
{
  "status": 200,
  "data": {
    "joined": {
      "eventId": 1,
      "startDate": "2019-07-28T09:00:00Z",
      "duration": 3,
      "address": "BOOK LAB TOKYO",
      "seatInfo": "ソファー席",
      "eventStatus": "yet"
    },
    {
      "eventId": 2,
      "startDate": "2019-07-27T10:00:00Z",
      "duration": 2,
      "address": "コメダ珈琲渋谷道玄坂上店",
      "seatInfo": "入って右のテーブル席",
      "eventStatus": "fin"
    },
    "yet": {
      "eventId": 3,
      "startSate": "2019-08-03T09:00:00Z",
      "duration": 3,
      "address": "FREEMAN CAFE",
      "seatInfo": "手前の席",
      "eventStatus": "yet"
    },
    {
      "eventId": 4,
      "startDate": "2019-08-04T09:00:00Z",
      "duration": 4,
      "address": "BOOK LAB TOKYO",
      "seatInfo": "ソファー席",
      "eventStatus": "yet"
    }
  }
}
```

* ``/event`` POST ... イベントの作成  
モックは、どんなeventを作成しても`ex)`と同じデータのみが返ります  
ex)  
```
{
  "status": 201,
  "data": {
    "eventId": 1,
    "startDate": "2019-07-28T09:00:00Z",
    "duration": 3,
    "address": "BOOK LAB TOKYO",
    "seatInfo": "ソファー席",
    "eventStatus": "yet"
  }
}
```

* ``​/event​/{eventId}`` GET ... イベント詳細  
ex)  
```
{
  "status": 200,
  "data": {
    "eventId": 1,
    "startDate": "2019-07-28T09:00:00Z",
    "duration": 3,
    "address": "BOOK LAB TOKYO",
    "seatInfo": "ソファー席",
    "eventStatus": "yet"
  }
}
```
PUTで更新、DELETEで削除できます(モックは生えてません)

* ``/event/{eventId}/users`` GET ... イベント参加者一覧  
モックは正しく返せてません  
ex)
```
{
  "status": 200,
  "data": {
    "userId": 1,
    "displayName": "朝活くん",
    "imagePath": "https://avatars0.githubusercontent.com/u/50159106",
    "content": "https://4.bp.blogspot.com/-m56DCo_VDbQ/UU--ubQ1vTI/AAAAAAAAO84/CWFZIAw-zxY/s1600/kaizoku_mark.png"
  },
  {
    "userId": 2,
    "displayName": "つちくん",
    "imagePath": "https://avatars0.githubusercontent.com/u/50159106",
    "content": "https://4.bp.blogspot.com/-m56DCo_VDbQ/UU--ubQ1vTI/AAAAAAAAO84/CWFZIAw-zxY/s1600/kaizoku_mark.png"
  }
}
```
* ``/event/{eventId}/user`` POST ... イベント参加  
ex)
```
{
  "status": 201,
  "data": {
    "userId": 1,
    "content": "https://4.bp.blogspot.com/-m56DCo_VDbQ/UU--ubQ1vTI/AAAAAAAAO84/CWFZIAw-zxY/s1600/kaizoku_mark.png",
    "comment": "おしゃべりしたい！"
  }
}

```

* ``/event/{eventId}/user/{userId}`` GET ... イベントに参加しているユーザのステータス詳細  
ex)  
```
{
  "status": 200,
  "data": {
    "statusId": 1,
    "userName": "asakatu-kun",
    "displayName": "朝活くん",
    "imagePath": "https://avatars0.githubusercontent.com/u/50159106",
    "content": "https://4.bp.blogspot.com/-m56DCo_VDbQ/UU--ubQ1vTI/AAAAAAAAO84/CWFZIAw-zxY/s1600/kaizoku_mark.png",
    "comment": "おしゃべりしたい！"
  }
}
```
PUTでステータス更新、DELETEで参加取り消しが出来ます(モックは生えてません)

* ``/event/{eventId}/joinevents`` GET ... 自分が参加しているイベント一覧  
ex)  
```
{
  "status":200, 
  "data":{
    "message":"success",
    "eventsList":[
        {
        "designDate":"月曜日 9:00 〜 12:00",
        "event":{
          "id":1,
          "startDate":"2019-07-01T00:00:00.000+0000",
          "duration":3,
          "address":"東京都渋谷区1-2-3",
          "seatInfo":"入り口の近く",
          "eventStatus":"progress",
          "createdAt":"2019-09-01T03:10:50.000+0000",
          "updatedAt":"2019-09-01T03:10:50.000+0000"
        }
      }
    ]
  }
}
```
