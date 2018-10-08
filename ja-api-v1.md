#エンドポイント
```
https://ticket-p2p.net/api/v1/
```

# 購入状況取得
すでに購入されたチケットの区分と、予約情報を取得します。

**CORS対応**

### URL
```
/salesConditions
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
      purchased: 6,
      capacity: 12
    },
    {
      name: "学生",
      purchased: 3,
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
|purchased|購入された数|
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
/issueTickets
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
      resevation: "B6"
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
    ticket: "NXXXXX",
    qrUrl: "https://"
  },
  {
    ticket: "NXXXXX",
    qrUrl: "https://"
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
|INVALID_GROUP|無効な区分|
|CAPACITY_OVER|定員超過|
|ALREADY_RESERVED|すでに予約された席|

# キャンセル
キャンセルします。これにより定員枠は開放されます。
キャンセルとは、nemアドレスのイベントへの紐付けを解くことであり、ブロックチェーン上でトランザクションが発生することを意味しません。
通報されて無効化されたチケットは、ダッシュボード経由でキャンセルすることができます。この機能は、購入者の都合が悪くなってキャンセルする場合に使います。

### URL
```
/cancelTicket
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
|INVALID_CUSTOMER_ID|無効な顧客ID|