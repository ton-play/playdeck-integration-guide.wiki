


## Payments via Telegram Stars

> Telegram stars is the internal currency of telegram. Payment through it can be made using **Wrapper**. 

### Step 1. Set up a publicly accessible webhook that accepts POST requests and set this url as game postback URL in Admin Panel

### Step 2. Generate payment link using [`requestPayment` method](https://github.com/ton-play/playdeck-integration-guide/wiki/Available-methods#requestpayment---amount-number-description-string-photourl-string-externalid-string----void)

### Step 3. Open payment link usin [`openTelegramLink` method](https://github.com/ton-play/playdeck-integration-guide/wiki/Available-methods#opentelegramlink-url-string--void)

### Step 4. _(optional)_ Confirm that incoming payment is correct by validation of `postback.checkout` event 

**Developer** can enable `pre-checkout` events on demand and approve that current payment is still valid, payer and order is correct and digital item is still available. **PlayDeck** does not send pre-checkout events by default. 


```json
{
    "hash": "68fa4570ea8134e9381a72b771ea00184db008be5ad98ab9283935653db3cb5d",
    "checkout": {
        "telegramId": 1234567890,
        "amount": 10,
        "externalId": "order_p_12"
    }
}

```

**Event is received by the endpoint on the backend of the game**

`hash` - event signature (validation described below)

**Server response status code 200: proceed payment**

Otherwise : stop payment procedure

### Step 5. On successful payment **PlayDeck** will notify by `postback.payment` event

**Important note: if you have passed `isTest` flag into `requestPayment` method you will receive postback event automatically after 5sec without   having to pay**

```json
{
    "hash": "68fa4570ea8134e9381a72b771ea00184db008be5ad98ab9283935653db3cb5d",
    "payment": {
        "telegramId": 1234567890,
        "amount": 10,
        "successful": true,
        "externalId": "order_p_12"
    }
}
```

**Event is received by the endpoint on the backend of the game**

`hash` - event signature (validation described below)



## **Payload signature validation**

We use a signature for each event to prevent malicious requests on your webhook endpoints. 

You can verify that this event was sent by the original **PlayDeck** service and the integrity of the data received by comparing the received hash parameter with the hexadecimal representation of the HMAC-SHA-256 signature of the data-check-string with the SHA256 hash of the **game_token** (provided from our side) used as a secret key.

Data-check-string is a concatenation of all received fields of the object payment ,  sorted in alphabetical order in the format key=<value> with a line feed character ('\n', 0x0A) used as a separator – e.g.

```
'amount=<amount>\nexternalId=<externalId>\nsuccessful=<successful>\ntelegramId=<telegramId>'

```

The full check might look like this:

```
data_check_string = ...
secret_key = HMAC_SHA256(<game_token>, "WebAppData")
if (hex(HMAC_SHA256(data_check_string, secret_key)) == hash) 
{
  // request is valid
}
```

_**Note:**_ you can use [this page](https://gist.github.com/anonymous/6516521b1fb3b464534fbc30ea3573c2) with Telegram auth validation as an example of a multi-language implementation of this logic (**look into comments section** for any other language implementations from community). Also, below is a ready-made javascript and python implementation:

javascript:
```javascript
const crypto = require('crypto');

function hmacSha256(data, key) {
  return crypto.createHmac('sha256', key).update(data).digest();
}

const p = {
  telegramId: 1234567890,
  amount: 10,
  successful: true,
  externalId: 'order_p_12',
};

const token = 'hpXXKPbIWT';
const expectedHash = '68fa4570ea8134e9381a72b771ea00184db008be5ad98ab9283935653db3cb5d';
const dataCheckString = Object.keys(p)
  .sort()
  .map((k) => `${k}=${p[k]}`)
  .join('\n');
const secretKey = hmacSha256(token, Buffer.from('WebAppData', 'utf-8'));
const computedHash = hmacSha256(dataCheckString, secretKey).toString('hex');

console.log(computedHash === expectedHash);
```

python:
```python
import hashlib
import hmac


def hmac_sha256(data, key):
    return hmac.new(key, data.encode("utf-8"), digestmod=hashlib.sha256)


p = {
    "telegramId": 1234567890,
    "amount": 10,
    "successful": "true",
    "externalId": "order_p_12",
}

token = "hpXXKPbIWT"
expectedHash = "68fa4570ea8134e9381a72b771ea00184db008be5ad98ab9283935653db3cb5d"
data_check_string = "\n".join(list(["{}={}".format(k, p[k]) for k in sorted(p.keys())]))
secret_key = hmac_sha256(token, "WebAppData".encode("utf-8")).digest()

print(hmac_sha256(data_check_string, secret_key).hexdigest() == expectedHash)
```

As a result, **for the example event above** we get data check string:

"amount=10\nexternalId=order_p_12\nsuccessful=true\ntelegramId=1234567890"

Using **the example game_token** =  hpXXKPbIWT to sign it and get **hash**=68fa4570ea8134e9381a72b771ea00184db008be5ad98ab9283935653db3cb5d. 

**All of the data above: request, hash and check string is an example of validation process.**
When validating the request you received from **PlayDeck**, hash you got in the event must match the data you received after signing the control check string with the token. This way you can make sure that you received the request exactly from **PlayDeck**. 

----
<div dir="ltr">

[Back: User token](User-token)

<div dir="rtl">

[Next: FAQ](FAQ)