# Kagzi, a free demo mascot by Personifold

Kagzi is a free demo mascot: an original character crafted with AI, free for anyone to use in an app, a site or a
video, also commercially, under the Creative Commons Attribution 4.0 licence (CC BY 4.0).
Credit it with the line in CREDIT.txt.

Page: https://personifold.com/free-mascot

Live demo (switch states in your browser): https://nimbarkparam.github.io/kagzi-free-app-mascot/demo/

## What is in the pack

| File | What it is |
|---|---|
| kagzi.lottie | The animated mascot as one dotLottie file, 512 x 512, with a state machine `mascot` and five states: idle, talk, celebrate, wave and thinking |
| poses/ | 6 transparent PNG poses, 512 px: hello, thinking, thumbs up, celebrate, oops and searching |
| character_sheet.png | Every pose, the colours and the do and do not list |
| demo/ | A small web page that plays the .lottie and switches states with buttons |
| LICENSE.txt, CREDIT.txt | The licence and the credit line to paste |

## Try the demo

Open the live demo at https://nimbarkparam.github.io/kagzi-free-app-mascot/demo/, or serve this folder with any local web server and open `/demo/`. A browser will not load the .lottie from a file://
address, so opening demo/index.html straight from disk shows nothing.

## Use it in your app

The .lottie runs in the free, open-source dotLottie players. Its state machine has one text input, `state`:
set it to idle, talk, celebrate, wave or thinking and Kagzi moves to that state.

Web (`npm install @lottiefiles/dotlottie-web`):

```js
import { DotLottie } from '@lottiefiles/dotlottie-web';

const player = new DotLottie({
  canvas: document.querySelector('#mascot'),
  src: '/kagzi.lottie',
  autoplay: true,
  stateMachineId: 'mascot',
});
player.addEventListener('load', () => {
  if (!player.isStateMachineRunning) {
    player.stateMachineLoad('mascot');
    player.stateMachineStart();
  }
});

// Later, for example when your app starts talking:
player.stateMachineSetStringInput('state', 'talk');
```

iOS (Swift Package `https://github.com/LottieFiles/dotlottie-ios`), with kagzi.lottie in your app bundle:

```swift
import DotLottie

DotLottieAnimation(fileName: "kagzi", config: AnimationConfig(autoplay: true, loop: true)).view()
```

Android (`com.github.LottieFiles:dotlottie-android`), with kagzi.lottie in `src/main/assets`:

```kotlin
DotLottieAnimation(
    source = DotLottieSource.Asset("kagzi.lottie"),
    autoplay = true,
    loop = true,
)
```

On iOS and Android, switch states with the player's state machine calls: load `mascot`, start it, and set
the text input `state` to the state you want. Each player's own README shows the calls for its version.

The PNG poses need no player: use them as images.

## Licence and credit

CC BY 4.0: use, share and change Kagzi for any purpose, commercial too, as long as you give credit. Paste this
line where you credit other work (an about screen, the page footer, the video description):

    Mascot: Kagzi by Personifold (https://personifold.com/free-mascot)

Kagzi is free for everyone, so it is not exclusive to your app. Want a mascot only your app will ever have? Every
mascot in the gallery is sold once, to one buyer: https://personifold.com/mascots

Questions: help@personifold.com
