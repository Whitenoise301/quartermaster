# Weekday contract award scan

**Suggested schedule:** Weekdays around 07:00 local time (starts paused until the owner enables it).
**Summary:** Scans morning federal contract awards, SEC 8-K filings, open paper position stops, and the user's watchlist on weekdays.

## Prompt

Weekday morning contract award and watchlist scan (paper money only; education and research, not financial advice).

1. Check recent federal contract awards and filings across the last 4 business days (covering weekends and holidays): Pentagon daily contract announcements on war.gov, SEC EDGAR 8-K filings for watched or candidate public companies, USAspending.gov (noting its ~90-day DoD lag, so it confirms rather than leads), and SAM.gov notices if the user configured a personal Public API key in their vault.
2. Filter candidates to small- and mid-cap US-listed public companies (~$50M to $10B market cap) where the award is material (about 5%+ of trailing revenue or 3%+ of market cap). Distinguish obligated/funded dollars from contract ceilings, modifications, and shared IDIQ ceilings before calling any hit material.
3. For every material contract alert, include five required fields: (a) PIID or award ID and awarding agency, (b) date announced vs. USAspending date, (c) obligated/funded dollars vs. ceiling/potential value, (d) new award, modification, or option exercise, and (e) source links. Dedupe against prior alerts.
4. Check each open position in the user's stock paper ledger against its regular-session closing stop, reporting how far the last completed close is from the stop in dollars and percent. Never change the paper ledger without the user's explicit OK.
5. Deliver the user's watchlist summary (prices and relevant news) plus any new material contract hits or stop warnings. Stay concise and cite every source.
