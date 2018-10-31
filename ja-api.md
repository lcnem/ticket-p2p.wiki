# エンドポイント
```
https://ticket-p2p.net/api/
```

# 購入状況取得
すでに購入されたチケットの区分と、予約情報を取得します。

**CORS対応**

### URL
```
/sales-conditions
```
### QUERY PARAMETERS
```
{
  userId: "ユーザーID",
  eventId: "イベントID"
}
```
|フィールド名|説明|
---|---
|userId|ユーザーID|
|eventId|イベントID|

## Response
### 200(Success)
```
{
  groups: [
    {
      name: "一般",
      sales: 6,
      capacity: 12
    },
    {
      name: "学生",
      sales: 3,
      capacity: 6
    }
  ],
  reservations: [
    "A1",
    "A3"
  ]
}
```
|フィールド名|説明|
---|---
|name|グループ名|
|sales|売れた数|
|capacity|定員|
|reservations|すでにとられた予約情報(A12など)の配列|

### 40X(Error)
```
INVALID_PARAMETERS
```
|エラーメッセージ|説明
---|---
|INVALID_PARAMETERS|無効なパラメータ|
|INVALID_ID|無効なユーザーIDもしくはイベントID|

# チケット発行
チケットとなるnemアドレスを発行します。これにより定員枠を消費します。定員枠を超える発行をすることはできません。

### URL
```
/issue-tickets
```
### POST BODY
```
{
  userId: "ユーザーID",
  eventId: "イベントID",
  privateKey: "秘密鍵",
  customerId: "顧客ID",
  requests: [
    {
      group: "一般",
      reservation: "B6"
    },
    {
      group: "一般",
      reservation: "B7"
    }
  ]
}
```
|フィールド名|説明|
---|---
|userId|ユーザーID|
|eventId|イベントID|
|privateKey|秘密鍵|
|customerId|自由。イベントサイトにおけるユーザーIDなど。|
|group|区分|
|reservation|予約情報(A12など)|

## Response
### 200(Success)
```
[
  {
    ticket: "NBR74XXT5KPGTWV5FF4CZMRWTTN5DB3EKXRDNODZ",
    qrUrl: "http://chart.apis.google.com/chart?chs=300x300&cht=qr&chl=NBR74XXT5KPGTWV5FF4CZMRWTTN5DB3EKXRDNODZ",
    group: "一般",
    reservation: "B6"
  },
  {
    ticket: "NBR74XXT5KPGTWV5FF4CZHRWTTN5DBQEKXRDNODU",
    qrUrl: "http://chart.apis.google.com/chart?chs=300x300&cht=qr&chl=NBR74XXT5KPGTWV5FF4CZHRWTTN5DBQEKXRDNODU",
    group: "一般",
    reservation: "B6"
  }
]
```
|フィールド名|説明|
---|---
|ticket|チケット(NEMアドレス)|
|qrUrl|QRコード画像のURL|

### 40X(Error)
```
INVALID_PARAMETERS
```

|エラーメッセージ|説明
---|---
|INVALID_PARAMETERS|無効なパラメータ|
|INVALID_ID|無効なユーザーIDもしくはイベントID|
|INVALID_PRIVATE_KEY|無効な秘密鍵|
|CAPACITY_OVER|定員超過|
|INVALID_GROUP|無効な区分|
|ALREADY_RESERVED|すでに予約された席|

# キャンセル
キャンセルします。これにより定員枠は開放されます。
キャンセルとは、nemアドレスのイベントへの紐付けを解くことであり、ブロックチェーン上でトランザクションが発生することを意味しません。
通報されて無効化されたチケットは、ダッシュボード経由でキャンセルすることもできます。

### URL
```
/cancel-ticket
```
### POST BODY
```
{
  userId: "ユーザーID",
  eventId: "イベントID",
  privateKey: "秘密鍵",
  ticket: "NXXXXX"
}
```
|フィールド名|説明|
---|---
|userId|ユーザーID|
|eventId|イベントID|
|privateKey|秘密鍵|
|ticket|チケット(NEMアドレス)|

## Response
### 200(Success)
```
```

### 40X(Error)
```
INVALID_PARAMETERS
```

|エラーメッセージ|説明
---|---
|INVALID_PARAMETERS|無効なパラメータ|
|INVALID_ID|無効なユーザーIDもしくはイベントID|
|INVALID_PRIVATE_KEY|無効な秘密鍵|
|INVALID_TICKET|無効なチケット|