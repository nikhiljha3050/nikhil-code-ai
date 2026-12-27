# The Hackathon Idea Vault — Single-Page Storefront

Interactive, single-page digital product storefront mounted at `/idea-vault` (and `/` in standalone preview).

## Architecture

```text
src/features/idea-vault/
├── index.ts
├── types.ts
├── data/
│   └── ideaVault.config.ts           # Single config file: INSTAGRAM_USERNAME, prices, 4 themes, FAQs
├── utils/
│   ├── selection.ts                  # Pure selection & dynamic pricing logic (no hardcoded totals)
│   ├── instagram.ts                  # URL-encoded ig.me/m/ checkout links + profile fallback
│   ├── analytics.ts                  # Optional privacy-safe Supabase event tracking (anon key only)
│   └── seo.ts                        # Dynamic title, meta description & Open Graph metadata
├── components/
│   ├── IdeaVaultPage.tsx             # Complete single-page /idea-vault storefront
│   ├── DigitalBookPoster.tsx         # Pure CSS/typography hardcover digital publication poster
│   ├── ThemeCard.tsx                 # Spoiler-free selectable concept card (number, name, theme, price)
│   ├── BundleOfferSection.tsx        # ₹499 Best Value bundle section (Save ₹297)
│   ├── PurchaseSummary.tsx           # Live desktop summary + sticky mobile bottom bar
│   ├── HowItWorksSection.tsx         # 4-step manual DM delivery process
│   ├── FaqAccordion.tsx              # Accessible 6-question FAQ accordion
│   └── InstagramFallbackModal.tsx    # Copyable DM message + Instagram profile fallback
└── supabase/
    └── schema.sql                    # Optional insert-only RLS analytics table
```

## Configuration

Edit `src/features/idea-vault/data/ideaVault.config.ts`:
- `INSTAGRAM_USERNAME` — currently set to `'nikhil.code.ai'` (without `@`).
- `ideas` — `SafeSight`, `Road Twin`, `Clinical Data Intelligence`, `EcoLoop Chain` (`₹199` each).
- `bundlePrice` — `499` (savings computed automatically against individual total `₹796`).

## Optional Supabase Analytics

Basic selection and checkout require **no database**. To enable privacy-safe event tracking:
1. Run `src/features/idea-vault/supabase/schema.sql` in your Supabase SQL Editor.
2. Add `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` to `.env` (public anon key only — never `service_role`).

## Verification

```bash
npm run verify:links   # Tests all selection states, pricing math & Instagram DM messages
npm run build          # TypeScript check + production Vite build
npm run dev            # Local preview server
```
