# Qi Gong Timer

An offline-capable timer for 5-minute Qi Gong routines. Pick a flow, press play, and move.

![Qi Gong Timer screenshot](screenshot.png)

## Features

Three interchangeable routines, about 5 minutes each:

- **Shake & Swing**: fluid movements built around arm swings and body waves.
- **Loosen Up**: joint mobility and isolation work, from rag dolls to wrist rolls.
- **Full Flow**: a full-body pass, head to toe.

The timer chimes when it's time to switch movements and beeps a countdown at 3 seconds. After the first load it works offline.

## Use it

Open the live app: <https://jeremy-mccarty.github.io/qi-gong-timer/>

**Add to your home screen**

1. Open the link in Safari (iOS) or Chrome (Android).
2. Tap **Share → Add to Home Screen**.
3. It launches fullscreen like a native app.

**Run locally**

Download `index.html` and open it in any browser.

## Customize

All three routines live in the `ROUTINES` object in `index.html`. Each step looks like this:

```js
{ name: "Movement Name", duration: 30, desc: "Brief cue for the movement" }
```

Add, remove or tweak steps as you like. After any change, bump the cache version in `sw.js` (for example `qigong-v1` to `qigong-v2`) so the service worker picks up the update.

## Built with

Vanilla HTML, CSS and JavaScript. No frameworks, no build tools, no dependencies.

## A note

Built with AI assistance rather than written line by line. Use at your own risk.

## License

MIT. See [LICENSE](LICENSE).
