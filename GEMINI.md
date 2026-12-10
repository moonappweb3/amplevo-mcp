# Amplevo

The `amplevo` MCP server connects to the user's Amplevo account (sign-in with OAuth on first use).

- `search_pages` finds pages that AI engines (ChatGPT, Perplexity, Gemini, Claude) cite for a topic, with the placements available on each. `brand_present: false` keeps pages that don't name the user's brand yet.
- `get_visibility` returns how often each engine names or cites the brand (rates 0 to 1, show them as percentages).
- `list_questions` lists tracked buyer questions with the latest answer per engine.
- `quote` locks a price and spends nothing; `book` spends from the user's Amplevo balance. Confirm with the user before booking, and check `get_balance` first.
- Prices are in USD cents.
