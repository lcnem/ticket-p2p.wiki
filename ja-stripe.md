# Stripeを使ったクレジットカード決済

## Node.JS、Stripeをつかったクレジットカードの例
### フロントエンド
```
//API"salesConditions"により、すでに購入された数などを取得しておく。
let general = [一般購入数];
let student = [学生購入数];
const generalPrice = [一般料金];
const studentPrice = [学生料金];

//以下より、PaymentRequestAPI用のコード。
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
//以上、PaymentRequestAPI用のコード。

Stripe.setPublishableKey("[Stripeの公開鍵]");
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
  //response.idが、クレジットカードの不可逆トークン。これをバックエンドに送信し、決済を完了させる。
  console.log(response.id);
  result.complete("success");
});
```
### バックエンド
```
const stripe = require('stripe')("[Stripeの秘密鍵]");

//Bodyパラメータ"token"に、response.idを入れた例。
let token = req.body.token;
var query = {
  amount: price,
  currency: 'jpy',
  card: token
};
await stripe.charges.create(query);
//決済完了。

//その後、API"issueTickets"を使う。
```
