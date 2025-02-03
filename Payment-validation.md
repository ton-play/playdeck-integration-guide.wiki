


## Payments via Telegram Stars

> Telegram stars is the internal currency of telegram. Payment through it can be made using **Wrapper**. 

To track successful payments, set up a publicly accessible webhook that accepts POST requests with the specified payload format. **For example, this:**

```json
{
"hash": "68fa4570ea8134e9381a72b771ea00184db008be5ad98ab9283935653db3cb5d",
"message": null,
"payment": {
    "telegramId": 1234567890,
    "amount": 10,
    "successful": true,
    "externalId": "order_p_12"
    }
}
```
Event types are defined by root keys.
**Event is received by the endpoint on the backend of the game**

hash - event signature. 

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

_**Note:**_ you can use [this page](https://gist.github.com/anonymous/6516521b1fb3b464534fbc30ea3573c2) with Telegram auth validation as an example of a multi-language implementation of this logic (**look into comments section** for any other language implementations from community). Also, below is a ready-made javascript implementation:

```javascript
async function validate(data, game_token) {
  const encoder = new TextEncoder()

  const checkString = await Object.keys(data.payment)
    .map((key) => `${key}=${data[key]}`)
    .sort()
    .join("\n")

  const tokenKey = await crypto.subtle.digest('SHA-256', encoder.encode(game_token))
  const secretKey = await crypto.subtle.importKey("raw", tokenKey, {name: "HMAC", hash: "SHA-256"}, true, ["sign"])
  const signature = await crypto.subtle.sign("HMAC", secretKey, encoder.encode(checkString))

  const hex = [...new Uint8Array(signature)].map(b => b.toString(16).padStart(2, '0')).join('')

  //console.log('original hash:', data.hash)
  //console.log('computed hash:', hex)

  return data.hash === hex
}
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