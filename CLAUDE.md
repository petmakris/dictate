# dictate — Claude instructions

A single static page: speech to text with Azure Speech, edited as you go.
Served by GitHub Pages from `main` at https://petmakris.github.io/dictate/.

## Rules

- **No build step.** `index.html`, `style.css` and `app.js` are served as they are.
  Libraries come from jsDelivr, pinned to an exact version or commit.
- **The key never enters the repo or the page.** It is pasted into the page once and
  kept in the browser's localStorage (`dictate.key`), sent to Azure only.
- **The page never acts on its own** (6 December 2026). Nothing listens until Start is pressed, and no form or panel opens until a button is pressed. An error says what happened, with a button for the fix.
- **Speech is Azure**, never the browser's own speech recognition.
- **Nothing is sent anywhere but Azure.** No analytics, no server.
- The look is the Sheet design on backdrop's `bd-snow`. House style applies: no native
  drop-down menus, toggle buttons for two to four choices.
- Work on `main` and push; the push is the deploy. GitHub Pages lets browsers keep files for 10 minutes, so every change to `style.css` or `app.js` raises the `?v=` number on its link in `index.html`.

## Checking a change

Serve the folder (`python3 -m http.server 8000`) and drive it with Playwright's
Chromium using a fake microphone: `--use-fake-device-for-media-stream
--use-file-for-fake-audio-capture=<wav>`, with the key put into localStorage first.
