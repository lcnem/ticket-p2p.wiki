# 使い方
**本情報は10月中に控えている大型アップデートに対応した情報です。**

[ちけっとピアツーピア](https://ticket-p2p.net)

Googleアカウントでログインしてください。

ちけっとピアツーピアのダッシュボードにて、まずは右下の+ボタンからイベントを作成します。
イベントの名前を入力します。

イベント詳細ページに移りますと、以下の機能があります。
- 販売開始
- 販売終了
- 改札用のQRコードスキャナ

### 販売開始
販売開始するまでに、
- イベント名
- 定員とその区分
  - 一般〇名、学生〇名というように設定します。

を編集します。

一旦販売開始ボタンを押されますと、編集できなくなるのでご注意ください。

販売開始ボタンを押すことによって、チケットとなるQRコード発行のAPIが有効化されます。

### 販売終了
販売終了ボタンを押すと、チケットとなるQRコード発行のAPIが停止し、改札用のQRコードスキャナが有効になります。
このとき、チケットを発行した分に比例して、ちけっとピアツーピアは手数料をいただきます(1枚当たり100円+税)。
支払われない場合、QRコードスキャナが有効化されませんのでご注意ください。

### QRコードスキャナ
改札には、QRコードスキャナのページを使うことができます。

QRコードスキャナのページはURLさえ完全に一致していればGoogleアカウントにログインせずお使いいただけるため、改札の担当者様がGoogleアカウントを共有する必要はありません。

読み取ると、有効か無効か、そして区分(一般や学生など)が表示されます。

## 拡張性
本チケットシステムは、イベントサイトからチケット購入サイトへ遷移させることなく、イベントサイト内にチケット販売を埋め込むことができるようになっています。処理の流れは以下のようになります。

### イベントサイト内で、Stripe等を利用した決済を済ませる
Stripeの場合
1. フロントエンドでStripe等の公開鍵を使ってクレジットカードの不可逆トークンを取得する
2. それをバックエンドに送信し、バックエンドではStripe等の秘密鍵を使って決済を完了させる

### チケット発行
1. イベントサイトのバックエンドから、ちけっとピアツーピアのチケット発行APIを利用してQRコードを取得する
2. 発行されたチケットをメールで送信する


ーーーーーーーーーー

**10月中に大型アップデートを控えています。以下は、アップデートされるまでの情報です。今後は古い情報となります。**
## 拡張性
本システムは、イベントサイトからチケット購入サイトへ遷移させることなく、イベントサイト内にチケット販売を埋め込むことを可能にするために、チケットとなるブロックチェーンのアドレス発行APIのみサポートしており、残数管理やメール送信はGoogle Apps Scriptで、決済処理はStripe等で行っていただくことになります。

## Google Apps Script
以下のスプレッドシートでは、GoogleAppsScriptを使用して残数管理やブロックチェーンアドレスのQR化、メールの送信までの処理を行っています。

[テンプレート](https://docs.google.com/spreadsheets/d/10joYkXCxWBa21Dw7r8wY8ny4JdZXv_CbPUeV0sWhzAc/edit?usp=sharing)

上記スプレッドシートを、ファイル→コピーを作成、をしてください。
コピーしたスプレッドシートから、ツール→スクリプトエディタを開くとGoogle Apps Scriptのコードが開けます。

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

## Node.JS、Stripeをつかったクレジットカードの例
### フロントエンド
```
const generalPrice = 0;
const studentPrice = 0;
const generalLimit = 0;
const studentLimit = 0;
let generalPurchased = 0;
let studentPurchased = 0;
//Google Apps ScriptにGetして取得しておく。

if(isNaN(general)) {
  general = 0;
}
if(isNaN(student)) {
  student = 0;
}

if(!general && !student) {
  return;
}

if (generalPurchased + general > generalLimit) {
  return;
}

if (studentPurchased + student > studentLimit) {
  return;
}

var price = generalPrice * general + studentPrice * student;

let supportedInstruments = [{
  supportedMethods: ['basic-card'],
  data: {
    supportedNetworks: [
      'visa',
      'mastercard'
    ]
  }
}];

let details = {
  displayItems: [
    {
      label: `一般: ${generalPrice} * ${general}`,
      amount: {
        currency: "JPY",
        value: (generalPrice * general).toString()
      }
    },
    {
      label: `学生: ${studentPrice} * ${student}`,
      amount: {
        currency: "JPY",
        value: (studentPrice * student).toString()
      }
    }
  ],
  total: {
    label: "合計",
    amount: {
      currency: "JPY",
      value: price.toString()
    }
  }
};

let request = new PaymentRequest(supportedInstruments, details, { requestShipping: false });

let result = await request.show();
if (!result) {
  return;
}

Stripe.setPublishableKey("公開鍵");
Stripe.card.createToken({
  number: result.details.cardNumber,
  cvc: result.details.cardSecurityCode,
  exp_month: result.details.expiryMonth,
  exp_year: result.details.expiryYear
}, async (status: any, response: any) => {
  if (response.error) {
    result.complete("fail");
    return;
  }
  console.log(response.id);
  result.complete("success");
});
```
### バックエンド
```
const stripe = require('stripe')("秘密鍵");

let token = req.body.token;
var query = {
  amount: price,
  currency: 'jpy',
  card: token
};
await stripe.charges.create(query);
//その後、GoogleAppsScriptにPost
```
