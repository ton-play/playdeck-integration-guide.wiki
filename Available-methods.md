

## Required Steps

### Exchange of information with the Wrapper

#### [`loading: (pct: number | undefined) => void`]()
```javascript
// This method is sent unilaterally only to our integration environment.
// Causes our integration environment to display the download percentage of your game.
// Accepts values from 0 to 100 as a percentage. If you do not pass a value when calling at all,
// then the method will automatically simulate loading up to 80%.
// In order for the progress bar to become a Play button, you need to pass the value 100.

const parent = window.parent.window;

// We call the loading method without passing a value
// so that the integration environment starts displaying the loading process
parent.postMessage({ playdeck: { method: 'loading' } }, '*');
// Artificially slow down the download completion call by 1 second
setTimeout(() => {
  parent.postMessage({ playdeck: { method: 'loading', value: 100 } }, '*');
}, 1000);
```
#### [`getPlaydeckState: () => boolean`]()
```javascript
// This method will return you information about
// whether our integration environment overlay is currently open.

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'getPlaydeckState' } }, '*');

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'getPlaydeckState') {
    window.isPlayDeckOpened = playdeck.value; // `value` === true or false;
  }
});
```
#### [`gameEnd: () => void`]()
```javascript
// This method is sent unilaterally only to our integration environment.
// It signals to our integration environment that the game has been over.
// After that we demonstrate the popup.

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'gameEnd' } }, '*');
```

### Payments

#### [`requestPayment: ( { "amount": number, "description": string, "photoUrl?": string, "externalId": string } ) => void`]()
```javascript
  /**
  * constraints:
  * amount >= 1 and integer
  * description.length <= 255
  */

  requestPayment: ("amount": number, "description": string, "photoUrl?": string, "externalId": string, "isTest": boolean) => { url: string }

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'requestPayment', value: {"amount": number, 
                                                                   "description": string, 
                                                                   "photoUrl?": string, 
                                                                   "externalId": string, // Unique order identifier in your system, which you can use to check in postback that payment was
                                                                   "isTest": boolean, // optional field, set true for get successful postback after 5sec automatically 
} } },'*'); 


window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'requestPayment') {
    console.log(playdeck.value); // { url: 'https://t.me/$XIVLvBpfOEsBBwAARs....' } // payment link
  }
});
```

> How to open links is described in the chapter **Sharing and opening links.**

#### [`getPaymentInfo: ( { externalId: string } ) => { paid: boolean, telegramId: number | null, datetime: number | null; }`]()

Get the payment status via our backend. It is performed using the externalId that was used at the time the payment was created.

```javascript

const parent = window.parent.window;

parent.postMessage({ playdeck: { method: "getPaymentInfo", value: { "externalId": string } } },'*');

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'getPaymentInfo') {
    console.log(playdeck.value); // PaymentInfo
  }
});
```

The PaymentInfo object looks like this:

```json
interface PaymentInfo {
  paid: boolean;
  telegramId: number | null;
  datetime: number | null;
  amount: number;
}
```

> If externalId order was paid, than paid=true, telegramId=payerTgId, datetime=payTime. Otherwise paid=false, telegramId=null, datetime=null


#### [`invoiceClosed: () => { status: 'paid' | 'cancelled' | 'failed' | 'pending' }`]()
Payment tracking via the telegram client. As soon as there is a change in the payment process, the variable update will be sent to the game. You cannot call it manually.
```javascript
const parent = window.parent.window;

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'invoiceClosed') {
    console.log(playdeck.value); // { status: 'paid' | 'cancelled' | 'failed' | 'pending' }
  }
});
```

#### [`sendTonTransaction: () => { status: 'success' | 'error', result?: { boc: string }, error?: Error }`]()
You can also make payments via [ton connect](https://docs.ton.org/v3/guidelines/ton-connect/overview). We provide a separate method for this:

```javascript
const parent = window.parent.window;

parent.postMessage({
  playdeck: {
    method: 'sendTonTransaction',
    value: {
      amount: 0.1 // 0.1 TON (not nanoton)
    }
  }}, '*')
```

After the call, the payment dialog box will open. If the user is not connected to the wallet account, the activation procedure will open, and then to continue the payment, you will have to call the method again.

### Advertising monetization

#### [`showAd: ()`]()

After this method call you can catch one or more of following events:

```javascript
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

**! Pay your attention ! :**

> Ad events can be changed anytime but we are guarantee that rewardedAd and errAd events will always exists.
> Depending on advert provider type of playdeck.value can be any.


## Highly Recommended Steps

### Getting user information

#### [`getUserProfile: () => Profile`]()
```javascript
// This method allows you to get user profile data

type Profile = {
  avatar: string,
  username: string,
  firstName: string,
  lastName: string,
  telegramId: number,
  locale: 'en' | 'ru',
  token: string, // You can read more about our jwt token https://github.com/ton-play/playdeck-integration-guide/wiki/4.--User-JWT
  params: { [key: string]: string }, // You can create a link with a query string to the game using the method customShare or getShareLink
  sessionId: string,
  currentGameStarted: number,
  tests: { labels:[] }  // game specific user labels (AB test etc)
};

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'getUserProfile' } }, '*');

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'getUserProfile') {
    console.log(playdeck.value); // Profile
  }
});
```

### Getting user platform

#### [`getPlatform: () => string`]()
```javascript

window.addEventListener('message', (event) => {
  const { playdeck } = event.data;
  if (playdeck?.method === 'getPlatform') {
    console.log('Platform:', playdeck.value); // "android", "ios", etc.
  }
});
```
| Value      | Platform |
| ----------- | ----------- |
| android      | Telegram for Android       |
| ios      | Telegram for iOS       |
| tdesktop      | Telegram Desktop (Windows/Linux)       |
| macos      | Telegram for macOS       |
| web      | Telegram Web K       |
| weba   | Telegram Web A        |

**web** and **weba** is a different realisation of Telegram web version. Selected randomly for each user on the Telegram side.

### Cloud save

#### [`setData: (key: string, value: string) => void`]()
```javascript
  /**
   * Set Data - use to save arbitrary data in between sessions.
   * @param {string} value - data (limit 10Kb)
   * @param {string} key - key name (length limit 50 symbols) 
  */
  setData: (key: string, value: string) => void

  /**
   * Get Data - use to obtain saved data.
   * @param {string} key - key name
   * @return
   * `{"playdeck": {
   *   "method": "getData",
   *   "value": "data",
   *   "key": "key"}
   * }`
  */
  getData: (key: string) => Object
```
#### [`getData: (key: string) => { key: key, value: data }`]()
```javascript
// This method allows you to read previously written data by key.
// If there is no value for this key, it will return an empty object.
// Use the `setData` method to save the data.

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'getData', key: key } }, '*');

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'getData') {
    if (playdeck.key === 'x') {
      window.customData = playdeck.value;
    }
  }
});
```

### Analytics

#### [`sendGameProgress: (achievements: Achievement[], progress: Progress) => void`]()
```javascript

  interface Achievement {
    name: string;
    description: string (optional);
    points: number (optional); // the number of points for which the achievement was awarded
    value: number (optional);  // the value of achievement (10 level, 5 enemies, etc )
    additional_data: {
      [key: string]: any;
    };
  };

  interface Progress = {
    level?: number;
    isLastLevel?: boolean;
    xp?: number;
  };

  /**
  * Send game progress in analytics
  * @param {Achievement[]} achievements - a list of achievements to report. This parameter is optional, but you must specify at least one of either "achievements" or "progress".
  * @param {Progress} progress - current progress data to be reported. This parameter is optional, but you must specify at least one of either "achievements" or "progress".
  */
  sendGameProgress: (achievements: Achievement[], progress: Progress) => void
  (for example: sendGameProgress: (achievements: [{name: 'Level 5', description: 'Reach 5th level', points: 100}], progress: {level: 5, isLastLevel: false}) )
```
#### [`sendAnalyticNewSession: (event: Event) => void`]()
```javascript
  /**
  * Recording a new game session. If your game has short sessions (for example, floppy bird), 
  * then count each attempt as a new session
  */
  sendAnalyticNewSession: () => void
```
#### [`sendAnalytics: (event: Event) => void`]()
```javascript
/* This method allows you to send game events to our integration environment*/

const parent = window.parent.window;

type Event = {
  name: string,
  type: string,
  user_properties: Record<string, any>,
  event_properties: {
    name: string,
    [key: string]: any,
  },
};

const event_example: Event = {
  type: 'click',
  user_properties: {},
  event_properties: {
    name: 'play_button',
  },
};
parent.postMessage(
  { playdeck: { method: 'sendAnalytics', value: event_example } },
  '*'
);
```

### Sharing and opening links

#### [`customShare: (object) => void`]()
```javascript
  // Creating a telegram link with a query string and starts the share procedure
  // You can get a query string from the game using the following methods getUrlParams and getUserProfile

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: "customShare", value: {[key: string]: string} } }, "*");
```
#### [`getShareLink: (object) => string`]()
```javascript
// Creating a telegram link with a query string
// You can get a query string from the game using the following methods getUrlParams and getUserProfile

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: "getShareLink", value: {[key: string]: string} } }, "*");

window.addEventListener("message", ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === "getShareLink") {
    console.log(playdeck.value) // link to the game
  }
});
```

- You can pass `key: value` into shared link params
- If `value` is not an Object, then Object with `key: default` will be created 
- You can retrieve this parameters later using `getUrlParams` and `getUserProfile` methods



#### [`openTelegramLink: (url: string) => void`]()
```javascript
// This method allows you to open links from within telegram clients
// Method is device aware:
// On Desktop clients links always open in an external browser (user's default browser in OS)
// On mobile clients:
// -- if link is telegram link (t.me, telegram.me) --> opens inside // telegram's internal browser
// -- if link to external resource (google.com, etc) --> open in an // external browser

const parent = window.parent.window;

parent.postMessage(
  {
    playdeck: {
      method: 'openTelegramLink',
      value: 'https://t.me/playdeckbot/market',
    },
  },
  '*'
);
```

#### [`hapticFeedback: (object) => void`]()
```
// selectionChanged — no params
parent.postMessage(
  { playdeck: { method: 'hapticFeedback', value: { type: 'selectionChanged' } } },
  '*'
);

// impactOccurred — one of: light | medium | heavy | rigid | soft
parent.postMessage(
  { playdeck: { method: 'hapticFeedback', value: { type: 'impactOccurred', style: 'medium' } } },
  '*'
);

// notificationOccurred — one of: error | success | warning
parent.postMessage(
  { playdeck: { method: 'hapticFeedback', value: { type: 'notificationOccurred', notificationType: 'success' } } },
  '*'
);
```

### User token

#### [`getToken: () => { token: token }`]()
```javascript
// This method allows you to get user JWT token

const { parent } = window;
parent.postMessage({ playdeck: { method: 'getToken' } }, '*');

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'getToken') {
    console.log(playdeck.value); // { token: '123456789...' }
  }
});
```

### WebApp API 

#### [`backButtonShow: () => void`]()

Control the native Telegram Mini App Back Button from inside your iframe game.

By default, the Playdeck wrapper manages the Back Button on behalf of the user (e.g. returning to the marketplace). These methods let your game take full control: while the game holds ownership, tapping the Back Button sends an event to the game instead of navigating the user away.

This method helps to show the Telegram Back Button and transfers ownership to the game.
While the game is in control, tapping the button will not trigger the wrapper's default "return to marketplace" action — the click is forwarded to the game as a backButtonClicked event instead.

```javascript
const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'backButtonShow' } }, '*');
```

#### [`backButtonHide: () => void`]()

```javascript

const parent = window.parent.window;
parent.postMessage({ playdeck: { method: 'backButtonHide' } }, '*');

```

#### [`backButtonClicked`]()

An event sent from the wrapper to your game whenever the user taps the Back Button while the game holds ownership (i.e. after calling `backButtonShow`).

You cannot call this method manually — subscribe to it with window.addEventListener.

```javascript

window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'backButtonClicked') {
    // User tapped Back — handle in-game navigation here
  }
});

```

Full example of BackButton API usage: 

```javascript

const parent = window.parent.window;

// 1. When entering a screen that needs a back button — take ownership
parent.postMessage({ playdeck: { method: 'backButtonShow' } }, '*');

// 2. Listen for taps
window.addEventListener('message', ({ data }) => {
  const playdeck = data?.playdeck;
  if (!playdeck) return;

  if (playdeck.method === 'backButtonClicked') {
    goToPreviousScreen();
  }
});

// 3. When leaving the screen — release ownership
parent.postMessage({ playdeck: { method: 'backButtonHide' } }, '*');
```

> Notes
> - If the wrapper was opened from the marketplace and the game calls `backButtonHide`, the Back Button reappears with the default "return to marketplace" action.
> - Ownership is automatically released when the game iframe is unloaded or the game session ends.
> - Calling `backButtonShow` multiple times is safe — the previous handler is replaced automatically.

----
[Back: Highly recommended steps](Highly-recommended-steps)
<div dir="rtl">

[Next: Tutorials](Tutorials)