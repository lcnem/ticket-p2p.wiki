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
  groups: {
    [groupName: string]: {
      reservation: string
    }
  },
  customerId: string
}
```
|フィールド名|説明|
---|---
|userId|ユーザーID|
|eventId|イベントID|
|privateKey|秘密鍵|
|groupName|区分|
|reservation|予約情報(A12など)|
|customerId|自由。イベントサイトにおけるユーザーIDなど。|

## Response
### 200(Success)
```
[string]
```
### 40X(Error)
```
errorMessage
```

QRコード画像のURLの配列