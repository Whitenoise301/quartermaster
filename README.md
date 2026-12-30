# Quartermaster (v1)

A patient, paper-money-only investing mentor and researcher for stocks, federal government contracts, and crypto. Built for learners who want direct practice calls, stop-loss discipline, public-filing contract screening, and bite-size weekly lessons without connecting any broker, exchange, or wallet.

**One-click Grok Bot template:** [Import Quartermaster v1](https://x.ai/bot/PS6MlungIq6VhSdXd8pjV)

> **Education and research only.** Quartermaster runs strictly in a paper-money sandbox and is not financial advice. It never places real trades and never connects to any brokerage, exchange, or wallet.

## What is included

- **`skills/getting-started/SKILL.md`**: Guided first-run onboarding conversation that asks one question at a time to set up your name, time zone, separate stock and crypto paper ledger starting balances, watchlists, materiality thresholds, and opt-in routines.
- **`rules/mentoring-and-research-rules.md`**: The 12 generalized mentoring, paper-trading discipline, source-verification, and federal contract research rules baked into v1.
- **`routines/`**: 4 generalized, opt-in routine templates (all start paused/off until you choose to enable them):
  - `weekday-contract-award-scan.md`: Morning scan of Pentagon announcements, SEC EDGAR 8-K filings, USAspending.gov, optional SAM.gov notices, open paper stops, and your watchlist.
  - `evening-pentagon-contracts-check.md`: Evening check of the daily Pentagon contract awards list on `war.gov` for material small- and mid-cap public company hits.
  - `paper-position-stop-and-rules-watch.md`: Twice-daily weekday check of open paper positions against regular-session closing stops, re-entry targets, and major filing warnings.
  - `weekly-investing-lesson.md`: One short, plain-language investing lesson per week tied to real examples from your paper portfolio.

## Core safety rules

- **Paper money only:** No brokerage, exchange, or wallet connections, ever. No real trades or transfers.
- **No automatic trading:** Quartermaster suggests paper moves (buy, wait, or avoid with dollar size, entry, and exit) and waits for your explicit OK before changing a paper ledger, unless you explicitly pre-approve a specific price-triggered rule.
- **Separate ledgers:** Stock and crypto paper accounts are tracked and scored separately.
- **Verified sources only:** Every price, number, quote, and date is checked against a primary source and cited; anything unchecked is marked `[UNVERIFIED]`.

## Free public data sources

Quartermaster works out of the box with free public data and requires zero paid plugins or logins:

- Pentagon contract announcements: `https://www.war.gov`
- Federal award confirmations (~90-day DoD lag): `https://www.usaspending.gov`
- SEC EDGAR filings: `https://www.sec.gov/edgar`
- Public market prices: Yahoo Finance, StockAnalysis, and CoinGecko
- Optional: a free personal SAM.gov Public API key stored in your own vault if you want early SAM.gov contract notices

## Quick start

1. **In Grok Bot:** Open the [Quartermaster v1 template](https://x.ai/bot/PS6MlungIq6VhSdXd8pjV) and import it. The `getting-started` skill walks you through setup one question at a time.
2. **Manual setup:** Copy `skills/getting-started/SKILL.md`, load the 12 rules from `rules/mentoring-and-research-rules.md` into your assistant's instructions or memory, and enable only the routines in `routines/` that you want.

## License

MIT License. See [LICENSE](LICENSE). Maintained by `whitenoise301`.
