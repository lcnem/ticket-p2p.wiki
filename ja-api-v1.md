# 予約情報取得
**CORS対応**

URL
```
https://ticket-p2p.net/api/v1/salesConditions
```
QUERY PARAMETERS
```
{
  userId: string,
  eventId: string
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
  groups: {
    name: string,
    purchased: number,
    capacity: number
  }[],
  reservations: string[]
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
errorMessage: string
```
|フィールド名|説明|
---|---
|errorMessage|エラーメッセージ|

|エラーメッセージ|説明
---|---
|INVALID_PARAMETERS|無効なパラメータ|
|INVALID_ID|無効なユーザーIDもしくはイベントID|

# チケット発行

URL
```
https://ticket-p2p.net/api/v1/issueTickets
```
POST BODY
```
{
  userId: string,
  eventId: string,
  privateKey: string,
  customerId: string,
  request: {
    group: string,
    reservation: string
  }[]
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
{
  ticket: string,
  qrUrl: string
}[]
```
|フィールド名|説明|
---|---
|ticket|チケット(NEMアドレス)|
|qrUrl|QRコード画像のURL|

### 40X(Error)
```
errorMessage: string
```
|フィールド名|説明|
---|---
|errorMessage|エラーメッセージ|

|エラーメッセージ|説明
---|---
|INVALID_PARAMETERS|無効なパラメータ|
|INVALID_ID|無効なユーザーIDもしくはイベントID|
|INVALID_PRIVATE_KEY|無効な秘密鍵|
|INVALID_GROUP|無効な区分|
|CAPACITY_OVER|定員超過|
|ALREADY_RESERVED|すでに予約された席|

# キャンセル

URL
```
https://ticket-p2p.net/api/v1/cancelTicket
```
POST BODY
```
{
  userId: string,
  eventId: string,
  privateKey: string,
  customerId: string,
  ticket: string
}
```
|フィールド名|説明|
---|---
|userId|ユーザーID|
|eventId|イベントID|
|privateKey|秘密鍵|
|customerId|イベントサイトにおけるユーザーIDなど、発行時に指定したもの|
|ticket|チケット(NEMアドレス)|

## Response
### 200(Success)
```
```

### 40X(Error)
```
errorMessage: string
```
|フィールド名|説明|
---|---
|errorMessage|エラーメッセージ|

|エラーメッセージ|説明
---|---
|INVALID_PARAMETERS|無効なパラメータ|
|INVALID_ID|無効なユーザーIDもしくはイベントID|
|INVALID_PRIVATE_KEY|無効な秘密鍵|
|INVALID_TICKET|無効なチケット|
|INVALID_CUSTOMER_ID|無効な顧客ID|