# Arkeos Gaming

Landing page, docs, and gaming app for [arkeos.xyz](https://arkeos.xyz).

Arkeos Gaming lets you play, bet and battle with real graded Pokémon cards and win real slabs and USDC. Powered by Solana. Powered by Collector Crypt.

## Stack

TanStack Start, Vite, Tailwind v4. Headers use Borsok. Body copy uses Nunito.

## Routes

- `/` — landing
- `/join` — landing
- `/docs` — overview
- `/docs/updates` — launch log
- `/docs/legal` — risk disclaimer, terms, privacy
- `/app` — gaming app (Pokéballs, Game Room, quests, rewards)

## Brand

The gaming logo is `public/app/img/logo-gaming.webp`. Brand colors are purple `#a90ff2`, orange `#FA6600`, amber `#FAB416`, and dark `#0d0d0d`.

The share card is `public/share-card.jpg`.

## Waitlist

The landing page still collects waitlist emails through Loops. The form endpoint lives in `src/lib/site.ts`.
