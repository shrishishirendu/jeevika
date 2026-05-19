# Jeevika — Voice-Driven Hindi Form Filling

A working prototype. An avatar (your photo) asks survey questions aloud in Hindi.
The user answers by voice. The answer is transcribed in Hindi (Devanagari).

## Run in 3 steps

```bash
npm install
npm run dev
```

Open the URL the terminal prints (usually http://localhost:5173) in
**Chrome or Edge**, then **allow microphone** when asked.

## Important

- **Use Chrome or Edge.** Hindi speech recognition (`hi-IN`) needs Chromium.
  Firefox and Safari will not transcribe Hindi properly.
- **Allow the microphone permission** when prompted.
- On Windows, if her voice sounds wrong, install a Hindi voice via
  Settings -> Time & Language -> Speech -> Add voices -> Hindi.

## Project layout

```
jeevika-app/
|- package.json
|- vite.config.js
|- tailwind.config.js
|- postcss.config.js
|- index.html
\- src/
   |- main.jsx     <- React entry point (do not edit)
   |- index.css    <- Tailwind directives
   \- App.jsx      <- THE main component, all your code lives here
```

The avatar photo is embedded as a base64 data URI inside `App.jsx`
(constant `AVATAR_SRC` near the top). To change it, replace that string
with a new base64 data URI of your image.

## Run inside Antigravity

1. Unzip this folder anywhere (e.g. `~/projects/jeevika-app`).
2. Open Antigravity -> Open Folder -> pick that folder.
3. Open the terminal inside Antigravity (Ctrl+`).
4. Run `npm install` then `npm run dev`.
5. Click the URL Vite prints, or use Antigravity's integrated browser.

## Troubleshooting

- **Styles look broken** -> Tailwind didn't kick in. Run `npm install` again
  and restart `npm run dev`. The package.json pins Tailwind v3.
- **Mic button does nothing** -> Browser blocked the mic. Click the lock
  icon in the address bar and re-enable microphone for `localhost`.
- **`npm install` fails with peer dependency errors** -> Try
  `npm install --legacy-peer-deps`.
- **Avatar speaks English instead of Hindi** -> Your OS has no Hindi voice
  installed. Chrome usually falls back to a cloud Hindi voice; if it
  doesn't, install one as above.
