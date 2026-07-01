<div align="center">

# 🔗 Tether Send

**Beam text between any two phones. Encrypted, instant, no app needed.**

Pair an iPhone and an Android in seconds. Type on one, it lands on the other — peer-to-peer, end-to-end encrypted, nothing stored anywhere.

[![Live Demo](https://img.shields.io/badge/live-tethersend.netlify.app-1a7f37?style=flat-square)](https://tethersend.netlify.app)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](./LICENSE)
[![PWA](https://img.shields.io/badge/PWA-installable-5a3fc0?style=flat-square)](https://tethersend.netlify.app)
[![No Backend](https://img.shields.io/badge/backend-none-black?style=flat-square)]()

[**Try it live →**](https://tethersend.netlify.app)

</div>

---

## What it is

Tether Send is the simplest way to move text between two phones. No download, no sign-up, no phone number. Open the link on both devices, scan a QR code, and whatever you type appears on the other screen in real time — ready to copy with a tap.

Everything travels **encrypted, straight device to device**. Nothing touches a server.

## Features

- **Cross-platform** — iPhone ↔ Android ↔ tablet ↔ laptop, any combination
- **No app, no account** — runs in the browser, pairs in seconds
- **End-to-end encrypted** — WebRTC data channels over DTLS, peer-to-peer
- **Zero storage** — no server, no database, no logs, no tracking
- **Featherlight** — it's just text, barely touches your data
- **Installable** — add to home screen, opens like a native app (PWA)
- **Light & dark** — respects your system theme
- **No ads, free forever**

## How it works

1. **Open the link** on both phones — [tethersend.netlify.app](https://tethersend.netlify.app)
2. **Pair them** — scan the QR code, or type the 4-letter room code
3. **Type** — your message lands on the other phone instantly, ready to copy

## Tech stack

| Layer | Tech |
|-------|------|
| **Frontend** | Vanilla HTML / CSS / JS — single static file, no framework, no build step |
| **Transport** | WebRTC data channels — peer-to-peer, DTLS encrypted |
| **Signaling** | PeerJS (public broker) for the pairing handshake |
| **NAT traversal** | Google STUN servers |
| **QR** | qrcode.js (generate) + jsQR (scan) |
| **App shell** | Web App Manifest + Service Worker — installable, offline shell |
| **Hosting** | Netlify — static files, HTTPS, no server code |
| **Analytics** | Cloudflare Web Analytics (cookieless, optional — off by default) |

## Run it locally

No build step. Clone and serve the static file over HTTPS (WebRTC requires a secure context):

```bash
git clone https://github.com/PushkarX-Code/Tether-Send.git
cd Tether-Send

# any static server works, e.g.
npx serve
```

Then open the local URL on two devices.

> **Note:** Pairing relies on the public PeerJS broker for signaling. It's a single point of failure — for production you'd self-host a PeerServer.

## Privacy & security

- Text travels **directly between the two devices**, encrypted with DTLS
- **No server** ever sees or stores your messages
- No accounts, no phone numbers, no cookies, no tracking
- The signaling broker only helps the two phones *find* each other — it never carries your text

## Browser support

Works on any modern browser with WebRTC and camera access — Safari (iOS), Chrome, Firefox, Edge. Camera QR scanning needs HTTPS.

## Roadmap

- [ ] Self-hosted PeerServer (remove public-broker dependency)
- [ ] File / image transfer
- [ ] Multi-device rooms
- [ ] Copy history within a session

## License

[MIT](./LICENSE) © 2026 Pushkar Choudhury

---

<div align="center">

**Made by Pushkar**

</div>
