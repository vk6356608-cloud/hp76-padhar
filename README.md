# HP 76 — Padhar Food Delivery Web App (v3)

Files included:
- `index.html` — Customer App + PIN-protected Owner Panel (PIN: `7676`) with Menu, Orders (with Clear All), and WhatsApp/UPI Settings + QR code
- `manifest.json` — PWA metadata
- `sw.js` — Offline cache worker

## Deploy on Android (GitHub + Cloudflare Pages)
1. Extract this ZIP so `index.html`, `manifest.json`, and `sw.js` are in the root folder.
2. Upload those files to a GitHub repository (`hp76-padhar`).
3. Connect the repo in Cloudflare Pages (Workers & Pages -> Create application -> Pages) and deploy.
4. Open the `https://...pages.dev` link in Chrome -> Menu -> Add to Home screen.
