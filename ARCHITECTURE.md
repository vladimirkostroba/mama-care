# Architecture

React views are grouped in `src/app`; shared persistence models and the Dexie database are in `src/database`; translation initialization is in `src/i18n`. The UI calls Dexie directly through focused event handlers in this first complete vertical implementation. IndexedDB is the only persistent application store; language preference is held in localStorage. ZIP backups use a manifest and serialized table data.

The PWA service worker caches the app shell and same-origin GET resources. No backend or account is used. Next architectural refinement: move event operations and backup validation into typed repositories/services, then split the page views into feature modules.

`src/features/HealthTrackers.tsx` provides the standalone allergen and digestion views. Their catalog seed and structured recipe records live in `src/database/extended-data.ts`; Dexie v2 adds stores while retaining v1 data. Educational wording avoids diagnosis and causal claims.
