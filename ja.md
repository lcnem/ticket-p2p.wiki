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

Stripe.setPublishableKey("");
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
const stripe = require('stripe')("");

let token = req.body.token;
var query = {
  amount: price,
  currency: 'jpy',
  card: token
};
await stripe.charges.create(query);
//GoogleAppsScriptにPost
```
