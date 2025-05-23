
## Validate initData

Every time you launch a game from **PlayDeck**, the telegram `initData` is passing to the URL in the format of url-safe encoded string

`#tgWebAppData=user%3D%257B%2522id%2522%253A189386667%252C%2522first_name%2522%253A%2522El.....`

This method allows to verify `initData` string.

`POST https://api.playdeck.io/api/v1/initdata/check?initData={initData}`


> 200: OK
```json
{
    "valid": Boolean,
    "active": Boolean,
    "userUid": Long
}
```

`valid` - is passed initData signed by PlayDeck
`active` - is passed initData was generated less than 1h
`userUid` - telegram id

----
<div dir="ltr">

[Back: Tutorials](Tutorials)

<div dir="rtl">

[Next: Payment Validation](Payment-Validation)
