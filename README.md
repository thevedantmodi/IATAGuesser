
## Install on your phone (PWA)

Deployed on Vercel as a static site (no build step: import the repo, framework preset "Other").
Open `/code-to-city/` on your phone, then:

- **iPhone (Safari):** Share → Add to Home Screen
- **Android (Chrome):** ⋮ menu → Install app

After the first load the game is cached and plays fully offline. When you change a precached file,
bump `VERSION` in `sw.js` so installed copies pick up the update.
