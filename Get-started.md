Inside **Playdeck**, your **Game** runs in an iFrame in **Wrapper**. Interaction between **Game** and **Wrapper** is built on window.postMessage. [Window: postMessage() docs](https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage)

![integration schema](https://pd-static.playdeck.io/static/PlayDeckOverview.png)


**Let's look at an example of listening to messages and processing data from Wrapper.**

```javascript
// Creating an event listener playdeck
window.addEventListener('message', ({ data }) => {
  if (!message || !data['playdeck']) return;

  pdData = data['playdeck'];

  // By default, playdeck sends "{ playdeck: { method: "play" }}" after pressing the play button in the playdeck-menu
  if (pdData.method === 'play') { 
    if (runner.crashed && runner.gameOverPanel) {
      runner.restart();
    } else {
      var e = new KeyboardEvent('keydown', { keyCode: 32, which: 32 });
      document.dispatchEvent(e);
    }
  }
  
  // Getting the playdeck-menu status, after using the getPlaydeckState method
  if (pdData.method === 'getPlaydeckState') {
    window.playdeckIsOpen = data.value; // if true, then the playdeck is open
  }
});

const parent = window.parent.window;

const payload = {
  playdeck: {
  method: 'getPlaydeckState',
  },
};

// calling the method
parent.postMessage(payload, '*');

```

> In this example, we track the event of pressing the "Play" button in the playdeck-menu, and also get the result of the getPlaydeckState method. Obviously, you can't call the method directly. We have saved the logic of constructing data for messages. For example, you want to use the loading method. To do this, you need to create an object with 2 fields: method, value Where the value of the method field will be the name of the method to be called, and the value field will be the loading state data.

**Message example:**

```javascript
const payload = {
  playdeck: {
    method: 'loading',
    value: 100,
  },
};

parent.postMessage(payload, '*');
```


Please find usage examples and detailed information on each method in our guide below.

----
[Back: Full process overview](Full-process-overview)
<div dir="rtl">

[Next: Required steps](Required-steps)