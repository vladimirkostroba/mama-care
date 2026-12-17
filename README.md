# Pump&Mom

A local-first complementary feeding organizer for families. React, TypeScript, Vite, Dexie/IndexedDB, i18next, and fflate. No account, server, or external data sync.

## Run locally

- `npm install`
- `npm run dev`
- `npm run build`
- `npm test`

Data lives in the browser's IndexedDB. Export a ZIP backup from Settings before clearing browser data or moving devices. The app includes German, English, Russian, Ukrainian, and Polish interface resources. A service worker caches the application shell for repeat offline access.

## Privacy and safety

Personal data remains in browser storage; backup files are created on demand. Educational content is not individual medical advice. The starter food catalog provides general labels and preparation notes, not clinical recommendations. Contact a clinician about a suspected reaction; severe symptoms need emergency care.
