# Dictate

Speak, and get the text to paste. The words appear as you say them, and you can
change them while you keep talking.

**Open it:** https://petmakris.github.io/dictate/

## How it works

1. The first time, paste an Azure Speech key and its region. The key stays in
   your browser's local storage and is sent to Azure only.
2. Speak. The phrase you are saying shows in grey and joins the text when Azure
   settles on it.
3. Press **Stop and copy**. The text is on your clipboard.

Click the text to change it at any time, even while you speak: new words keep
arriving at the end. Pick **English** or **Greek** in the dock. The text stays in
the browser until you press **Clear**.

Ctrl+Enter (Cmd+Enter on a Mac) starts, and stops and copies, from anywhere on
the page. The tab title ends in "· listening" while it listens, so a desktop
shortcut can tell which a press will do.

## What it is made of

- Plain HTML, CSS and JavaScript, with no build step. GitHub Pages serves the
  repo as it is.
- [Azure Speech SDK](https://learn.microsoft.com/azure/ai-services/speech-service/)
  for the browser, loaded from jsDelivr.
- [backdrop](https://github.com/petmakris/backdrop) for the ground: the snow look.

## Run it locally

Any static server works, for example `python3 -m http.server 8000`, then open
`http://localhost:8000`. The microphone needs `localhost` or HTTPS.

MIT licence.
