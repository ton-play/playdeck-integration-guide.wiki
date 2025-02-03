
## Get token

You can get a user token using the [getToken()](Available-methods#gettoken----token-token-) method


## Decode JWT
JWT is an encoded JSON, so you can easily decode it. Many libraries allow you to do so, or you can check it manually via [jwt.io](https://jwt.io/)

1. Visit [jwt.io](https://jwt.io/)
2. Paste your JWT into the Encoded field

![example decoded jwt](https://pd-static.playdeck.io/static/210033.jpg)

You can check all available libraries to work with JWT token [here](https://jwt.io/libraries).


## Validate User JWT

This method allows to verify if a User JWT token is valid or not.

`POST https://api.playdeck.io/api/v1/oauth/check?token={UserJWT}`


> 200: OK
```json
{
    "valid": false,
    "active": false,
    "userUid": null
}
```

For server side validation you can use this public key [download](https://pd-static.playdeck.io/static/public.key)

----
<div dir="ltr">

[Back: Tutorials](Tutorials)

<div dir="rtl">

[Next: Payment Validation](Payment-Validation)
