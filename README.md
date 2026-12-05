# DokanMitro (দোকান মিত্র) — Frontend Prototype

Bangla-first mobile web app that tells a mudi shop owner what to reorder, within their cash.
Aethermind 2026 Round 1 prototype. All data is dummy.

## Run
```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # production build in dist/
npm run build:single  # also writes dist/single.html (one self-contained file)
```

## Screens (hash routes)
- `#home` — urgent items, weekly sales, quick actions, credit-record consent
- `#snap` — snap a supplier memo → simulated AI read → confirm quantities → stock updated
- `#count` — weekly count (type / +− / simulated voice); sales = opening + purchases − closing
- `#reorder` — cash slider + Ramadan toggle → most-urgent-first list that never exceeds cash
- `#pool` — nearby shops pool, countdown to 8 pm, progress, per-item savings, join

## Structure
```
src/
  components/  TopBar, BottomNav, ProductImage (photo + drawn fallback), StatCard, Toast, SideIntro
  pages/       Home, Snap, Count, Reorder, Pool
  hooks/       useHashTab (routing), useCountdown
  utils/       data.js (dummy data), forecast.js (moving avg × festival factor, budget fit + self-check), format.js (Bangla digits, ৳)
  styles/      tokens.css (colors, light/dark), global.css (shell + shared), pages.css
  assets/      logo.svg
```

## Notes
- Stock photos: Unsplash (unsplash.com, Unsplash License), hot-linked. Offline or blocked → drawn letter tiles.
- Icons: lucide-react. Font: Hind Siliguri (Google Fonts).
- Simulated: memo OCR, Bangla voice input, pool data. Swap in real APIs in `pages/Snap.jsx` and `pages/Count.jsx`.
