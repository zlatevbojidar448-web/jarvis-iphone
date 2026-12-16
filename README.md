# J.A.R.V.I.S. — iPhone starter

This is a zero-cost, local-first web app prototype.

## Included
- Dark holographic-style interface
- Browser speech input (if supported by the browser)
- Spoken responses via device text-to-speech
- Local notes/memory stored in browser localStorage
- Basic commands: time, date, remember, recall, clear memory
- PWA manifest and service worker

## Important limitations
This is not yet a full conversational AI. It does not connect to OpenJarvis or an AI model, and it does not access phone functions beyond browser permissions. No API key or paid service is included.

## Put it online for free using GitHub Pages
1. Create a GitHub account or sign in.
2. Create a new public repository named `jarvis-iphone`.
3. Upload `index.html`, `manifest.json`, and `sw.js` from this folder.
4. In repository Settings -> Pages, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Open the published HTTPS address in Safari on iPhone.
6. Safari Share -> Add to Home Screen.

Use HTTPS for microphone permissions. iOS speech recognition support can vary; if the microphone button does not work, use the text field.

## Privacy
Notes are stored in the browser on this device. Clearing Safari website data may remove them. Do not store passwords or sensitive information.
