# AgentID

> Public identity and reputation pages for on-chain agents and wallets on Kite.

![Language: TypeScript](https://img.shields.io/badge/language-TypeScript-3178c6)

## Overview

AgentID turns a Kite address into a readable public profile: live on-chain
activity, balances, token holdings, and an estimated reputation tier. It is a
client-side single-page app that reads public KiteScan (Blockscout) APIs
directly — no backend, no wallet connection, and no transactions. The current
deployment is read-only; profile edits and tipping are preview-only surfaces.

## Features

- Address lookup on Kite Mainnet (chain `2366`) and Testnet (chain `2368`), with a persisted network toggle.
- Live on-chain data from KiteScan: address info, transaction/token-transfer counters, native KITE balance, token holdings, and a merged recent-activity feed.
- Estimated reputation tier and score derived from on-chain transaction activity (`untrusted` → `rookie` → `verified` → `trusted` → `elite`).
- Honest empty and error states when an address has no on-chain history or when KiteScan is unreachable.
- In-memory client cache (60s TTL) for repeated profile and activity lookups.
- Deterministic identicon avatars and deep-linkable profile URLs (`/0x…`) with browser back/forward support.
- Demo mode (`?demo=true`) that renders synthetic sample profiles for screenshots and previews.

### Preview-only surfaces

These are intentionally mock/cosmetic until a dedicated backend ships, and are labeled as such in the UI:

- Sample/featured agents are a curated list (KiteScan exposes no "notable addresses" feed).
- Profile editing saves a local browser overlay only — nothing is written on-chain or to a backend.
- The tipping modal is preview-only and does not connect a wallet or send funds.
- "Services consumed", "Bought items", and the detailed reputation/AgentScore breakdown use sample data.
- The kpass delegation toggle is a session-only UI state.

## Tech stack

- React 19 + TypeScript
- Vite 6 (build/dev) with `@vitejs/plugin-react`
- Tailwind CSS 4 via `@tailwindcss/vite`
- viem 2 for chain definitions and value formatting
- lucide-react for icons
- KiteScan / Blockscout v2 REST APIs for on-chain data

## Getting started

### Prerequisites

- Node.js 18+
- pnpm (a `pnpm-lock.yaml` is committed)

### Installation

```bash
pnpm install
```

### Configuration

No runtime secrets are required. AgentID reads public KiteScan APIs directly
from the browser and is safe to deploy as a static site.

| Variable | Required | Purpose |
| --- | --- | --- |
| `DISABLE_HMR` | No | Build/dev only. Set to `true` to disable Vite HMR and file watching (useful in automated environments). |

### Running

```bash
pnpm dev        # start the dev server on http://localhost:3000
pnpm lint       # type-check with tsc --noEmit
pnpm build      # production build to dist/
pnpm preview    # preview the production build locally
pnpm clean      # remove dist/ and generated server.js
```

## Usage

- Home (`/`): search for a Kite address, pick from sample agents, or open the demo profile.
- Profile (`/0x…`): live KiteScan profile with core metrics, an activity feed, and on-chain summary; switch between Mainnet and Testnet via the header toggle.
- Edit (`/0x…/edit`): cosmetic display-name/bio/socials form saved locally for the session.
- Append `?demo=true` to a known sample address to render synthetic data.

On-chain data is sourced from the KiteScan Blockscout v2 endpoints
(`https://kitescan.ai/api/v2` for Mainnet, `https://testnet.kitescan.ai/api/v2`
for Testnet).

## Project structure

```
src/
  App.tsx            # routing, screens (home / profile / edit), modals
  main.tsx           # React entry point
  components/         # presentational UI (hero, stat cards, activity items, header/footer)
  lib/
    kite-chain.ts     # Kite Mainnet/Testnet chain config, viem clients, formatters
    kitescan-api.ts   # KiteScan Blockscout v2 API client
    profile.ts        # profile assembly + estimated tier/score
    activity.ts       # merged native + token-transfer activity feed
    cache.ts          # in-memory TTL cache
    mock-data.ts      # sample/preview data
public/brand/         # Kite logo assets
```

## Deployment

The project is a static Vite app and deploys to Vercel. `vercel.json` rewrites
all non-asset routes to `index.html` so client-side routes (`/0x…`) resolve.

```bash
vercel deploy --prod
```

## Status

Preview / v0.1. Live, read-only on-chain data (lookup, balances, tokens,
transactions, token transfers, activity feed) is real and verified against
KiteScan. Reputation tiers/scores are estimated from public activity, not an
official AgentScore. Featured agents, the services/purchases tabs, the tipping
modal, and profile editing are mock or local-only previews until a dedicated
backend ships. There are no automated tests in this repository.

## License

No license specified.
