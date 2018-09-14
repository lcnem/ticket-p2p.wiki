# 使い方
以下のGoogleスプレッドシート+Google Apps Scriptを複製することで、独自のUIで簡単にサイトに独自のチケット販売システムを埋め込むことができます。

[テンプレート](https://docs.google.com/spreadsheets/d/10joYkXCxWBa21Dw7r8wY8ny4JdZXv_CbPUeV0sWhzAc/edit?usp=sharing)

複製した後、使う前に、GASのコード内の以下のパラメータに各自のものを代入してください。値は、ちけっとピアツーピアのイベント編集画面に表示されています。
```
{
  userId: string,
  eventId: string,
  nonce: string
}
```

Google Apps Script内で、APIとして公開を行うと、表示されるURLに、GETリクエストを送ることでdoGet関数が、POSTリクエストを送ることでdoPost関数が実行されます。

## doGet
今までに購入されたチケット数を返します。

パラメータ
```
```
返り値
```
{
  general: number,
  student: number
}
```
## doPost
チケットを購入します。GASの仕様上、bodyパラメータはJSONでは認識されないため、`application/x-www-form-urlencoded`形式でお送りください。

パラメータ
```
{
  name: string,
  email: string,
  general: number,
  student: number,
  price: number,
}
```
返り値
```
"Success"
```