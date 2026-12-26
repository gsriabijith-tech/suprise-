# A night of lanterns

An interactive, single-page gift website made for Akshaya.

## What’s inside

1. Her name drawn in fireflies
2. A photo with a caption
3. Lanterns that reveal notes
4. Envelopes to open
5. Promises to tick
6. A bouquet that drops petals
7. A “days of us” counter and a letter

## Run it

Open `index.html` in any modern browser. There is nothing to install or build. Fonts load from Google Fonts, with fallbacks when offline.

## Make it yours

Edit the `CONFIG` block in `index.html`:

| Key | What it changes |
| --- | --- |
| `recipient`, `sender`, `tagline` | Names and tagline |
| `daysTogether`, `togetherSince` | Day count and start month (typed by hand) |
| `giftLabel` | Text on the opening button |
| `notes` | Envelope messages |
| `promises` | Checklist items (keep 5) |
| `letterBody` | Closing letter |
| `voiceUrl` | Your voice recording, e.g. `voice.mp3` |
| `backgroundMusicUrl` | Background song |

The photo is `couplePhoto` in the `ASSETS` block.

## Publish with GitHub Pages

1. Upload `index.html` and `README.md` to a repository.
2. Go to **Settings → Pages**.
3. Choose **Deploy from a branch**, select `main` and `/ (root)`, then save.

## Privacy

A published site can be seen by anyone with the link, and a public repository also exposes the names, messages and embedded photo.
