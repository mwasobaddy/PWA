# SIGHT Lab

SIGHT (Somatic Emotional Regulation Research) is a privacy-first PWA for a four-step somatic check-in: scan, identify, ground and heal, then track. It is designed to run on the device, with no personal check-in data sent to a server.

Live research prototype: [sight-app.vercel.app](https://sight-app.vercel.app)

> This repository is the Phase 1 rebuild scaffold. It is **not** the deployed prototype.

## Status

The application shell is in place: Next.js 16 App Router, TypeScript, Tailwind CSS 4, a web app manifest, Dexie for on-device storage, Zustand for state, and Jest and Playwright in the toolchain.

The product screens are not built yet. `src/app/page.tsx` is still the Next.js starter page, the root layout still carries the starter metadata, and `next-pwa` is installed but not configured. The live prototype at the link above was built separately and is the version people can use.

This repository is where the next version will be assembled. Do not treat it as a finished product.

## What is planned

- The four-step check-in flow, with clear exits and no forced disclosure.
- On-device storage of check-ins, with export and delete controls.
- A research mode that records only what a participant consents to share.
- Installable PWA behaviour, including offline use.
- Accessible controls for people in distress, including reduced motion and large touch targets.

## Stack

- Next.js 16 and React 19
- TypeScript
- Tailwind CSS 4
- Dexie and `dexie-react-hooks` for IndexedDB
- Zustand for local state
- `next-pwa` and Workbox
- Jest and Playwright for tests
- ESLint

## Getting started

Requirements: Node 20 or newer.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

The manifest is at `public/manifest.json`, but it is not linked from the root layout yet. Configuring `next-pwa` and linking the manifest are part of the next phase.

## Tests

Jest and Playwright are installed, but this scaffold does not define test scripts yet. Add the scripts and the first tests with the check-in flow, not after it.

## Limitations

- No product UI beyond the starter page.
- The manifest is not linked and the service worker is not configured.
- No test suite yet.
- Not deployed from this repository.
- The deployed prototype and this rebuild are separate codebases. Changes here do not update the live site.

## Author

Kelvin Mwangi Wanjohi, Nairobi, Kenya.

- Email: kelvinramsiel@gmail.com
- LinkedIn: [linkedin.com/in/kelvin-mwangi-wanjohi](https://www.linkedin.com/in/kelvin-mwangi-wanjohi)
- GitHub: [github.com/mwasobaddy](https://github.com/mwasobaddy)
