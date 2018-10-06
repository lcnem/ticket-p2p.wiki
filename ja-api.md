# チケット発行API

URL
```
https://ticket-p2p.net/api/issueTickets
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
qr: string[]
```
|フィールド名|説明|
---|---
|qr|QRコード画像のURLの配列。|

### 40X(Error)
```
errorMessage: string
```
|フィールド名|説明|
---|---
|errorMessage|エラーメッセージ|
