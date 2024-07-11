### 7. Advertising

Call this method for showing ads

[`showAd: ()`](#show-ad)

After this method call you can catch one or more of following events:

```typescript
const { parent } = window;
parent.postMessage({ playdeck: { method: "showAd"} },'*');

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'rewardedAd') {
    console.log(playdeck.value); // user has been watched ad
  }
  if (playdeck.method === 'errAd') {
    console.log(playdeck.value); // something went wrong at advert provider
  }
  if (playdeck.method === 'skipAd') {
    console.log(playdeck.value); // user has been skip ad
  }
  if (playdeck.method === 'notFoundAd') {
    console.log(playdeck.value); // advert provider doesn't return any ad
  }
  if (playdeck.method === 'startAd') {
    console.log(playdeck.value); // user has been started watching ad
  }
});
```

**! Pay your attention !** : 
1. Ad events can be changed anytime but we are guarantee that `rewardedAd` and `errAd` events will always exists. 
2. Depending on advert provider type of `playdeck.value` can be any. 


