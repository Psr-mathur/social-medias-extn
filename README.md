<div align="center">

# Social Medias

**A Microsoft Edge extension that opens WhatsApp, Telegram, Instagram and Twitter (X) in their own window with one click.**

[![Microsoft Edge Add-on](https://img.shields.io/badge/Microsoft%20Edge-Get%20the%20add--on-0078D7?logo=microsoftedge&logoColor=white)](https://microsoftedge.microsoft.com/addons/detail/cjapfgniakmglebdacejbkjmffcbfmja)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285F4)
![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)
![Year](https://img.shields.io/badge/built%20in-2023-lightgrey)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<img src="docs/popup.png" alt="The extension popup: WhatsApp, Telegram, Instagram and Twitter icons in a row" width="300" />

</div>

---

## About

I built this in **March 2023** as one of my first React projects, to solve a small everyday annoyance: I kept a browser tab open for each messaging and social app and lost them among my other tabs.

**Social Medias** sits in the browser toolbar. Click it and a small popup shows four icons. Click an icon and that app opens in its **own compact window (850 × 650)**, apart from your working tabs.

The extension is **published on the Microsoft Edge Add-ons store** (category: *Social*) and has been installed by **100+ users**.

## Features

- **One-click access** to WhatsApp Web, Telegram Web, Instagram and Twitter (X)
- **Separate window** for each app, so chats stay out of your tab strip
- **Lightweight**: about 60 kB of gzipped JavaScript, no background scripts, no tracking, no data collected
- **Manifest V3**, the current extension platform for Chromium browsers

## Tech stack

| Area      | Choice |
| --------- | ------ |
| UI        | React 18 (functional components) |
| Tooling   | Create React App (`react-scripts` 5) |
| Platform  | Chromium extension, Manifest V3 (`action.default_popup`) |
| Store     | Microsoft Edge Add-ons |

## How it works

The React app *is* the extension popup. `public/manifest.json` declares `index.html` as the toolbar popup, and CRA's production build outputs a folder that Edge or Chrome can load directly.

Each icon is a small component that calls `window.open` with fixed window dimensions:

```js
window.open("https://web.whatsapp.com/", "_blank", "statusbar=no,height=650,width=850");
```

`"homepage": "."` in `package.json` makes CRA write **relative** asset paths, which an extension popup needs.

## Project structure

```
social-medias-extn/
├── public/
│   ├── index.html          # Popup HTML shell
│   └── manifest.json       # Extension manifest (MV3)
├── src/
│   ├── index.js            # React entry point
│   ├── App.js              # Lays out the four launcher icons
│   ├── style.css           # Popup sizing and icon styles
│   └── Components/
│       ├── Whatsapp.js
│       ├── Telegram.js
│       ├── Instgram.js
│       ├── Twitter.js
│       └── icons8-*.png     # App icons
└── docs/
    └── popup.png           # Screenshot used in this README
```

## Getting started

### Install from the store

Install from [**Microsoft Edge Add-ons**](https://microsoftedge.microsoft.com/addons/detail/cjapfgniakmglebdacejbkjmffcbfmja).

### Build from source

Requires [Node.js](https://nodejs.org/) 16 or later.

```bash
git clone https://github.com/Psr-mathur/social-medias-extn.git
cd social-medias-extn
npm install
npm run build
```

### Load it as an unpacked extension

1. Open `edge://extensions` (or `chrome://extensions` in Chrome).
2. Turn on **Developer mode**.
3. Click **Load unpacked** and select the generated `build/` folder.
4. Pin **Social Medias** to the toolbar and click it.

### Local development

```bash
npm start
```

This serves the popup UI at `http://localhost:3000` with hot reload, which is handy for styling. Run `npm run build` and reload the extension to test it inside the browser.

## Looking back

This was an early project, and building it taught me:

- how browser extensions are put together (manifests, popups, permissions, and the store submission and review process)
- how to adapt a standard React/CRA build to a non-standard host (relative asset paths, putting the manifest in the build output)
- that a narrow, single-purpose tool is the right size for shipping a first real product to users

### Ideas for a v2

- [ ] Let users choose, add and reorder their own sites (saved with `chrome.storage`)
- [ ] Use `chrome.windows.create({ type: "popup" })` for app-style windows without browser chrome
- [ ] Add LinkedIn and Facebook (the icons are already in the repo)
- [ ] Drop the unused `tabs` permission
- [ ] Migrate from Create React App to Vite

## Credits

App icons by [Icons8](https://icons8.com). WhatsApp, Telegram, Instagram and Twitter/X are trademarks of their respective owners. This project is not affiliated with them.

## License

Released under the [MIT License](LICENSE). The app icons are from Icons8 and are covered by [their own license](https://icons8.com/license), not MIT.

## Author

**Prakash Mathur** · [GitHub @Psr-mathur](https://github.com/Psr-mathur)

If you find this useful, consider giving the repo a ⭐.
