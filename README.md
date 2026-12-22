# Satyfinance

Satyfinance is a privacy-first, client-side personal finance workspace for tracking daily expenses, monthly budgets, upcoming scheduled bills, spending analytics, and the ongoing cost of long-lasting purchases.

- **Live Deployment:** https://satyfinance.vercel.app/
- **Repository:** https://github.com/satyearth/project-finance

## Features

- **Dashboard:** Quick natural-language expense entry, monthly budget hero card with inline editing, settled vs. scheduled breakdown, daily averages, 7-bucket spending chart, and lifespan tracker.
- **Natural-Language Quick Add:** Enter expenses in plain language (for example, `Coffee ₹250 Food`); Satyfinance extracts the amount, category, and date.
- **Product Lifespan Amortization:** Spread multi-month purchases across their useful life to view true daily and monthly costs, linked cleanly to source transactions.
- **Calendar:** Inspect daily settled spending and upcoming scheduled bills by date, with a validated day-details modal for quick entry.
- **Transactions & Analytics:** Search, filter, and sort month-scoped expenses alongside category mix, burn velocity, and monthly KPI summaries.
- **Multi-Currency Display:** Store base values in `INR` with dynamic display conversion for `INR`, `USD`, `EUR`, and `GBP` (approximate static rates).
- **Data Portability:** Export full-workspace JSON backups or RFC-4180 CSV files, and restore from JSON/CSV with merge or replace previews.
- **Responsive UI:** Dedicated desktop sidebar and mobile navigation drawer/bottom bar.

## Technology Stack

- **Framework:** Next.js 16 (App Router, Turbopack)
- **UI & Language:** React 18, TypeScript (strict mode)
- **Styling:** Tailwind CSS 3, PostCSS, custom editorial light design tokens (`src/app/globals.css`)
- **Typography & Icons:** Geist VF (local), `@fontsource/ibm-plex-mono`, `@tabler/icons-react`
- **Effects:** `canvas-confetti`
- **Persistence:** Browser `localStorage` (no backend, database, or authentication)
- **Testing & Linting:** Vitest, Testing Library, jsdom, ESLint 9 flat config

## Getting Started

```bash
git clone https://github.com/satyearth/project-finance.git
cd project-finance
npm install
npm run dev
```

Open `http://localhost:3000` in your browser.

### Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Next.js development server |
| `npm run dev:fast` | Start the development server with `--turbo` |
| `npm run build` | Build the production bundle |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint across the repository |
| `npm test` | Run the Vitest test suite once |
| `npm run test:watch` | Run Vitest in watch mode |

## Architecture Overview

- `src/app/` — Root layout (`layout.tsx`), global styles/tokens (`globals.css`), local Geist fonts, and dynamic client entry (`page.tsx`).
- `src/context/FinanceContext.tsx` — Hydration-safe global state via `useSyncExternalStore`, ref-synchronized CRUD actions, midnight rollover sync, and analytics calculations.
- `src/components/` — Dashboard, calendar, transactions, analytics, settings, layout, common badges/icons, and modal components.
- `src/utils/` — NLP parser, local-calendar date and currency formatters, `localStorage` validation/migration/recovery, JSON/CSV backup helpers, ID generation, sample data, and confetti wrapper.
- `src/constants/` & `src/types/` — Shared category/currency definitions and TypeScript data contracts.
- `src/__tests__/` — Unit and component integration tests covering parser, storage, formatters, backups, context, and UI flows.

## Privacy & Local Data Storage

All financial records are stored locally in your browser via `localStorage` under the following keys. No account, server, or external API is used.

- `satyfinance_transactions_v2`
- `satyfinance_budget_v2`
- `satyfinance_currency_v2`
- `satyfinance_amortized_v2`
- `satyfinance_demo_cleared_v1`

Because data lives in the browser, use **Settings → Data & Backups** to export regular JSON backups.

## Deployment

Satyfinance is deployed as a zero-config Next.js application on Vercel at https://satyfinance.vercel.app/.
