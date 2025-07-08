# 🧾 Good Games Payments API Documentation

**Base URL:**  
```
https://pay.good-games.xyz/v1
```

---

## 📍 Step 1: Create New Merchant

**Endpoint:**  
```
POST /auth
```

### Request Payload
```json
{
  "name": "string",
  "webhook": "string"
}
```

| Field   | Type   | Description               | Required |
|---------|--------|---------------------------|----------|
| name    | String | Name of your merchant     |  true    |
| webhook | String | URL for webhook callbacks |  true    |

### Response
```json
{
  "name": "string",
  "paymentKey": "string",
  "webhook": "string",
  "key": "string"
}
```

| Field       | Type   | Description                       |
|-------------|--------|-----------------------------------|
| name        | String | Merchant name                    |
| paymentKey  | String | Key used for payments            |
| webhook     | String | Registered webhook URL           |
| key         | String | Merchant API authentication key  |

---

## 💰 Step 2: Create New Payment Invoice

**Endpoint:**  
```
POST /invoice
```

### Request Payload
```json
{
  "title": "string",
  "description": "string",
  "orderId": "string",
  "amount": integer
}
```

| Field       | Type    | Description                  | Required |
|-------------|---------|------------------------------|----------|
| title       | String  | Title of the payment invoice |  true    |
| description | String  | Description of the invoice   |  true    |
| orderId     | String  | Your unique order ID         |  true    |
| amount      | Integer | Amount to be paid (in Stars) |  true    |

### Request Headers 

```
X-Auth-Tpay: $paymentKey
```

### Response
```json
{
  "url": "string"
}
```

| Field | Type   | Description                            | 
|-------|--------|----------------------------------------|
| url   | String | URL to redirect the user for payment   |

---

✅ **Example Flow**
1. **Create Merchant** → Receive your `paymentKey` and `key`.
2. **Create Invoice** → Get the payment `url`.
3. **Redirect Customer** → Customer completes payment via the URL.
4. **Receive Webhook** → Payment status updates sent to your webhook.

### Webhook payload example

```json
{
  "hash": "abc123def456",
  "payment": {
    "telegramId": 123456789,
    "amount": 2500,
    "successful": true,
    "externalId": "ext-987654321"
  }
}
```

`hash` - message signature that you can validate [using this logic](https://github.com/ton-play/playdeck-integration-guide/wiki/Payment-validation#payload-signature-validation) (use your $paymentKey instead of $token in this example)

`payment.telegramId` - payer telegram id

`payment.amount`     - amount in XTR (stars)

`payment.successful` - always true if you has been received this webhook

`payment.externalId` - unique order id in your system    
