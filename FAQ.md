Q: How do I know that my game is running inside telegram?

A: In case of iframe launch there is no way to detect it, but we pass `telegram=true` and `playdeck=true` query parameter into every game url so you can check it and find out telegram startup

---

Q: How to determine exact response within multiple [`getData()`](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#2-cloud-save) calls ?

A: Each [`getData()`](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#2-cloud-save) response contains `key` field according to requested data `key`

---

Q: How much data can I store via [`setData()`](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#2-cloud-save) ?

A: We have limit for `data` = 10Kb and `key` length <= 50 symbols

---

Q: How do I know that user in my game is properly authenticated?

A: You have the method [`getToken()`](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#1-getting-user-information) that returning `token` field . It is JWT format of token and you can easily [read it](https://github.com/ton-play/playdeck-integration-guide/wiki/4.--User-JWT#decode-jwt) and [validate](https://github.com/ton-play/playdeck-integration-guide/wiki/4.--User-JWT#validate-user-jwt) over API or inplace with [public key](https://pd-static.playdeck.io/static/public.key)

---

Q: How do I know that the Play button has been pressed?

A: By clicking on the Play button Wrapper [sends a message](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#lets-look-at-an-example-of-listening-to-messages-and-processing-data-from-our-wrapper). You can listen to it just like the rest of the methods.
The wrapper will send a payload with the following structure:

```
{ playdeck: { method: "play" } }
```

---

Q: How will I know that the download has been completed?

A: Upon reaching the end of the loading, the Wrapper will fire event `loaded`.

Q: Is it possible to implement the functionality of a referral system or game rooms?

A: Yes. Our platform supports format links: https://t.me/playdeckbot/market?startapp=eyJnYW1lIjp7I... The params "startparam" contains a non-standard jwt.
These links can be obtained inside the game using the [customShare](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#3-sharing-and-opening-links) or [getShareLink](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#3-sharing-and-opening-links) methods. And you can get parameters using [getUserProfile](https://github.com/ton-play/playdeck-integration-guide/wiki/2.-Integration-guide#1-getting-user-information)
