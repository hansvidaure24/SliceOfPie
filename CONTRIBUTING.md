# Contributing

## Setup

Needs Node 22.12+ or Node 24.

```bash
npm install
npm run dev          # starts the dev server at localhost:5173
```

The first `dev` or `build` downloads the pinned OCR models (~13 MB) into `public/ocr/`.

## Tests

```bash
npm test             # Vitest unit tests
npm run build
npm run test:e2e     # Playwright e2e (install Chromium first: npx playwright install chromium)
```

## Code style

- TypeScript strict mode, no `any`
- No framework — vanilla TS with explicit DOM updates
- Buttons use `data-action` attributes, not inline handlers (CSP requirement)
- Money math goes through `bill.ts` and rounds via `money.ts`

## Pull requests

- One clear change per PR
- Run `npm test` and `npm run test:e2e` before opening
- Describe what changed and why in the PR body
