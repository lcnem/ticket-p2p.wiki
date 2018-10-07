# Stripeを使ったクレジットカード決済

## Node.JS、Stripeをつかったクレジットカードの例
### フロントエンド
```
const generalPrice = [一般料金];
const studentPrice = [学生料金];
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
