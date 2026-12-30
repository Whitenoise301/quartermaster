# Paper position stop and rules watch

**Suggested schedule:** Twice each weekday around 09:35 and 16:05 Eastern (starts paused until the owner enables it).
**Summary:** Checks open paper positions against closing stops, re-entry targets, and major filing warnings at market open and close on weekdays.

## Prompt

Paper position stop and rules watch (paper money only; education and research, not financial advice). Runs twice each weekday: after market open to confirm the prior close, and after market close for the closing check.

1. Read the user's stock paper ledger (read-only) and cross-check regular-session closing prices across two public price sources for every open paper position and watched stock with an active rule.
2. Check each open position against its closing stop (and whether it closed within 3% of the stop), check watched tickers against any user-set re-entry or buy-target rules, and check SEC EDGAR 8-K filings and company press releases for serious warnings (guidance cuts, covenant breaches, waiver lapses, or auditor/CFO departures).
3. If no rule triggered and no serious warning applies, stay quiet and send nothing.
4. When a rule triggers or a serious warning appears, deliver the triggered rule, verified numbers, source links, and a direct mentor call (buy/wait/avoid with size, entry, and exit).
5. Never modify the paper ledger without the user's explicit OK, unless the user has explicitly pre-approved a specific price-triggered rule for that ticker; if a pre-approved rule fires, back up the ledger, record the paper trade at the verified regular-session close, and report the fill immediately.
