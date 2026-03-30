Q: How to debug apps in Telegram?

A: You can debug your app using webview devtools from Telegram Desktop ([guide](https://core.telegram.org/bots/webapps#debug-mode-for-mini-apps))

---

Q: I need/don't need caching inside Telegram 

A: You can control how webview is caching data using `Cache-Control` http headers ([guide](https://old-docs.ton.org/v3/guidelines/dapps/tma/tutorials/step-by-step-guide#create-your-mini-app))

---

Q: How do I know that my game is running inside PlayDeck?

A: In case of iframe launch there is no way to detect it, but we pass `telegram=true` and `playdeck=true` query parameter into every game url so you can check it and find out telegram startup

---

Q: How to determine exact response within multiple [`getData()`](Available-methods#getdata-key-string---key-key-data-data-) calls ?

A: Each `getData()` response contains `key` field according to requested data `key`

---

Q: How much data can I store via [`setData()`](Available-methods#setdata-key-string-data-string--void) ?

A: We have limit for `data` = 10Kb and `key` length <= 50 symbols

---

Q: How do I know that user in my game is properly authenticated?

A: You have the method [`getToken()`](Available-methods#gettoken----token-token-) that returning `token` field . It is JWT format of token and you can [read more about it](User-token) and [validate](User-token#validate-user-jwt) over API or inplace with [public key](https://pd-static.playdeck.io/static/public.key)

---

Q: How do I know that the Play button has been pressed?

A: By clicking on the Play button **Wrapper** [sends a message](Get-started). You can listen to it just like the rest of the methods.
The wrapper will send a payload with the following structure:

```
{ playdeck: { method: "play" } }
```

---

Q: How will I know that the download has been completed?

A: Upon reaching the end of the loading, the Wrapper will fire event `loaded`.


----
<div dir="ltr">

[Back: Payment Validation](Payment-Validation)

<div dir="rtl">

[Next: Contact us](Contact-us)

