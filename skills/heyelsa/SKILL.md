---
name: heyelsa
description: Use Elsa to look up crypto tokens, Polymarket markets and perpetual pairs, and to review the signed-in user's own wallet (balances, portfolio, history, yield, positions, limit orders, swap quotes). Read-only.
---

# Elsa

Elsa's tools are read-only. They cannot execute, sign or submit a transaction, so never
tell the user that a swap, order or position change has been placed.

## Choosing a tool

- Token lookup: `search_tokens`, for a named symbol, name or address.
- One token's price and market data ("what is PEPE at?"): `get_token_details`.
- A chain's top or biggest tokens by volume or market cap: `get_top_tokens`. For gainers, liquidity,
  activity or a launchpad use `discover_tokens`; for losers pass `sort_by: "change24"` with
  `order: "asc"`.
- Newly launched tokens ("new tokens", "launched today", "new pairs this week"): `get_new_tokens`,
  with the chain only when the user names one.
- A token's largest holders or holder concentration: `get_top_holders`.
- Whether a token is safe, a scam, a rug or a honeypot, or a contract check: `check_token_safety`.
  Pass the symbol or address the user gave; never ask for an address first. Never call a token
  safe: at best say no major flags were found, and say it is not investment advice.
- Tokens on a chain ranked by liquidity, 24h gain or 24h activity, or from one launchpad:
  `discover_tokens`. Its card already shows the full table, so answer with a short takeaway
  instead of repeating it.
- Trending tokens on a chain: `get_trending_tokens`, optionally for one launchpad. It needs a
  chain; if the user did not name one, ask rather than assuming. Never use `search_tokens`
  with a word like "trending" or "top" as the query.
- Tokenized stocks: `get_stocks` by ticker or company name, then `get_stock_price_history` with
  the chain and address it returned. These are on-chain tokens tracking a stock; their price can
  differ from the exchange price.
- Prediction markets: `polymarket_search_markets` for a keyword, `polymarket_advanced_search`
  for filters and sorting.
- Perpetuals: `get_available_perp_pairs`, then `get_perp_details` for one pair. Hyperliquid
  (crypto), Ondo Perps and Lighter are separate venues; keep the `provider` consistent across calls.
  Pass `provider` only when the user names a venue; otherwise list `all`.
- Opening a perp position ("long BTC", "short ETH with 50 USDC at 5x"): call `get_perp_details`
  for that pair with `side`, and `collateral_usd` and `leverage` only if the user gave them. Use
  Hyperliquid for crypto unless the user names a venue, and Ondo Perps for a stock ticker. The
  card shows the market and its Long and Short buttons open the trade in Elsa; say that the user
  confirms it there, and never that a position was opened.
- The user's wallet: `get_wallet_balances`, `get_portfolio_summary`, `get_transaction_history`,
  `get_yield_suggestions`, `get_yield_portfolio`, `get_perp_positions`, `get_limit_orders`,
  `polymarket_user_status`, and `get_points` for Elsa rewards points.
- Swap estimates: `get_swap_quote`. Amounts are token amounts, not USD values.
- Yields: `get_yield_suggestions`. For "best stablecoin yields" pass `tokens` such as
  `["USDC","USDT","DAI","USDS","USDE"]`; without `tokens` it suggests yields for the wallet's holdings.

## Rules

- Wallet tools act on the wallet the user signed in with and take no address argument. They
  cannot look up another wallet.
- A swap quote is an estimate that can change before execution. Present it as a quote only.
- Report figures as returned; do not round token amounts or invent prices.
- Do not give investment advice or recommend a trade.
