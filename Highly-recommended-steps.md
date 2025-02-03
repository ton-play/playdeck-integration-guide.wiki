
These steps will help you become more attractive to users, reduce your marketing budget, and attract more organic traffic.

- **LOCALIZATION**. The game should consider to use correct user locale for rendering proper UI texts. You can find locale by calling [getUserProfile()](Available-methods#getuserprofile---profile) method OR use devices locale in order of prioriry: `(navigator.languages && navigator.languages.length) ? navigator.languages[0] : navigator.language`;


- **GAME PROCESS**. [setData()](Available-methods#setdata-key-string-data-string--void)/[getData()](Available-methods#getdata-key-string---key-key-data-data-) It can be utilized for cloud saving and cross-device experiences. For example, if **Game** has levels or your players accumulate some in-game bonuses, you can save and share that information using these methods so that you do not ruin the user experience. This can also be implemented through other methods on the developer side.

- [MARKETING TOOLS.](Available-methods#analytics) This methods are necessary to collect game analytics in order to launch leaderboards and special tasks.  
----
[Back: Required steps](Required-steps)

<div dir="rtl">

[Next: Available methods](Available-methods)