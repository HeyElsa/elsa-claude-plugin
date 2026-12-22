# Heyelsa for Claude

Read-only crypto data from [Elsa](https://www.heyelsa.ai) in Claude: look up tokens, check a
contract for red flags, browse prediction markets and perpetual pairs, and review your own
Elsa wallet.

The plugin adds Elsa's hosted MCP server (`https://mcp.heyelsa.ai/mcp`) and a skill that tells
Claude which tool fits which question. Nothing runs on your machine.

## What you can ask

- "Is PEPE on Ethereum safe? Check the contract for red flags."
- "What tokens are trending on Base right now?"
- "Show the top holders of this token."
- "Find Polymarket markets about the next Fed decision."
- "What is in my Elsa wallet right now?"
- "Quote a swap of 100 USDC to ETH on Base."

## Signing in

Claude asks you to sign in to Elsa when you add the plugin. You sign in on `app.heyelsa.ai`
with your wallet or email and choose what Claude may read: portfolio, positions, activity,
rewards and profile. Wallet tools always use the wallet you signed in with and cannot look up
another wallet.

To disconnect, open Settings in Elsa and choose Disconnect under Connected apps.

## Read-only

Elsa in Claude cannot execute, sign or submit a transaction, and it never holds your keys.
A swap quote is an estimate; to trade, you send the request yourself in Elsa and approve it in
your wallet. A token safety check is not investment advice.

Perpetuals and Polymarket data are not available in every region.

## Tools

| Area | Tools |
|---|---|
| Tokens | `search_tokens`, `get_token_details`, `check_token_safety`, `get_top_holders`, `get_top_tokens`, `get_trending_tokens`, `discover_tokens`, `get_new_tokens` |
| Tokenized stocks | `get_stocks`, `get_stock_price_history` |
| Prediction markets | `polymarket_search_markets`, `polymarket_advanced_search`, `polymarket_user_status` |
| Perpetuals | `get_available_perp_pairs`, `get_perp_details`, `get_perp_positions` |
| Your wallet | `get_wallet_balances`, `get_portfolio_summary`, `get_transaction_history`, `get_yield_suggestions`, `get_yield_portfolio`, `get_limit_orders`, `get_swap_quote`, `get_points`, `get_profile` |

## Support and privacy

- Support: <https://app.heyelsa.ai/support>
- Privacy policy: <https://app.heyelsa.ai/privacy-policy>
- Terms of service: <https://app.heyelsa.ai/terms-of-service>
