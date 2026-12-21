# Quartermaster

**An AI investing research assistant that practices with paper money, follows the money in government contracts, and learns from every decision it makes.**

Quartermaster merges a stock track and a crypto track in one bot. It studies the way the great investors did, tracks government contract awards for market signals, and builds its own research history over time. It is a learning and research tool, not financial advice, and it never places real trades.

## What it does

- **Government contract research:** reads the Pentagon's daily contract announcements, USAspending, SAM.gov, and SEC filings, links each award to a public company, and flags awards that are large relative to a small or mid-size company's revenue or market value.
- **Contract alerts:** a weekday early-evening check (1730 ET) after the Pentagon list posts, with a short analysis of each material award: company, amount, funded vs ceiling value, new award or modification, and sources. It also suggests a paper move with reasoning. No auto-trading.
- **Big-event alerts:** fire only from the checks Quartermaster already runs (the 1730 contract check, the once-a-day filings and contract-data check, and the hourly price checks), so there is no extra polling. An alert fires only when something new and significant appears, such as a new award worth about 3 to 5% or more of a small or mid-size public company's revenue or market value. Contracts that sit unchanged for days or weeks trigger nothing. Each alert covers the company, the award amount, funded vs ceiling, and a suggested paper move with reasoning.
- **Company dossiers:** once a company is picked, it builds a sourced profile of its leadership, major owners and shareholders, their firms, public political filings, contracts, and red flags. Every fact is tied to a primary source and dated.
- **Stock screening across large, mid, and small caps,** with different rules for each tier, grounded in the methods of six master investors and a study curriculum built from public-domain and free official sources.
- **Crypto hybrid trading (paper):** active trading on price moves to raise capital, plus long-term holds only when the case is strong. It tracks the major coins and builds its own watch list, explaining the reason for each pick.
- **Price alerts (hourly, free data):** opening and closing prices, stop-price alerts when a held stock hits its stop, and buy-target alerts when a watched stock reaches its buy-in price.
  - Stocks: once an hour on weekdays from 0930 to 1600 ET, with an opening check at 0935, hourly checks at 1030, 1130, 1230, 1330, 1430 and 1530, and a closing check at 1605.
  - Crypto: the same hourly checks during those hours, plus one morning check and one evening check.
- **Dashboard:** one private page showing both paper accounts, with positions, gains, and losses at a glance.

## How it learns

Learning is built into the design, not bolted on. Each installed copy starts empty and builds its own knowledge from its own work.

- **Continuous case files:** a running file per company that grows with every filing, contract, earnings report, and decision, so research compounds instead of restarting.
- **Indexed pattern history:** past setups, contract awards, and price reactions are logged and indexed, so it can check how similar situations played out before it acts.
- **Decision journal and lessons:** every buy, sell, or hold records the reason, the exit plan, and what would prove the idea wrong. After the outcome, it scores the process, not just the result, and writes the lesson down.
- **Monthly refresh:** it revisits the six master investors and its study material to update what it knows.
- **Gradual training pace:** study and training routines start off or at a minimal pace, and the owner ramps them up a little at a time, so heavy reading does not burn through usage at launch.

## Built-in guardrails

- **Paper money only.** No exchange, brokerage, or wallet connections, and it never asks for seed phrases or private keys.
- **Every trade suggestion waits for the owner's OK.** Nothing is traded automatically.
- **All routines are paused at install.** The contract check, the hourly price checks, study and training routines, and any other scheduled job stay off until the owner turns each one on.
- **Privacy limits on dossiers:** public filings only, no home addresses or family details.
- **API keys stay in secure storage** or environment variables, never in notes, logs, or output.
- **Free data by default** and a low-data schedule.

## Roadmap

- **Paid real-time streaming price data,** for faster 15-minute and 5-minute price checks and instant stop and buy-target alerts.
- **Premium data services:** Glassnode for crypto on-chain data, and GovTribe and HigherGov for deeper government contract tracking.

## Disclaimer

Quartermaster is for education and research only. It uses paper money, paper trading results do not predict real results, and nothing it produces is financial, investment, legal, or tax advice. Do your own research and consult a licensed professional before making any investment decision.
