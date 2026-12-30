---
name: marsedge-perp-arbitrage
description: Analyze cross-exchange perpetual futures spreads, 8-hour normalized funding-rate carry APR, 45-minute discrete settlement traps, and four-leg after-fee ROE across 15 CEX and Perp DEX venues.
---

# MarsEdge Perpetual Arbitrage Analyzer

Evaluate two-legged delta-neutral perpetual futures spread and funding-rate carry opportunities across 15 centralized exchanges (Binance, OKX, Bybit, Bitget, Gate, KuCoin, MEXC, HTX) and on-chain perpetual DEXs (Hyperliquid including HIP-3 builder pools, Lighter, Lighter RH, Aster, Arcus, Polymarket Perps, Kalshi Perps) spanning 900+ crypto assets, 24/7 tokenized US equities (`NVDA`, `TSLA`, `AAPL`, `MSFT`, `MSTR`, `COIN`, `QQQ`, `SPY`), and tokenized gold (`PAXG`, `XAUT`).

## When to Use This Skill

- Comparing live cross-exchange or intra-exchange (`USDT` vs. `USDC`) perpetual futures spreads against 1-hour to 30-day directional historical baselines before entering a mean-reversion trade.
- Screening delta-neutral perpetual funding-rate carry APR across mixed `1h`, `4h`, and `8h` settlement clocks while filtering out imminent (`<= 45m`) adverse discrete funding deductions (`FUNDING_TRAP`).
- Simulating realistic four-leg round-trip after-fee net USDT profit, leveraged margin ROE, single-leg liquidation buffer, and Spot-Perp vs. Perp-Perp fee savings.

## What This Skill Does

1. **1-Second Top-of-Book Spread Verification (`marsedge_scan_spreads`)**: Evaluates executable `Short Bid1 - Long Ask1` entry spreads against `1h–30d` same-direction historical means (`deviation_pct`), per-leg quote freshness (`quote_age_ms`), and visible L1 order-book depth (`min_top_book_usdt`).
2. **8-Hour Normalized Funding Carry & Trap Filtering (`marsedge_scan_funding_carry`)**: Converts `1h` DEX funding rates (Hyperliquid, Lighter) and `1h/4h/8h` CEX rates onto a common `8h` basis across `8,900+` contracts, calculates four-leg fee breakeven holding hours, and flags or excludes `<= 45m` `FUNDING_TRAP` settlements.
3. **30-Day Excursion Percentiles & Leveraged 4-Leg ROE Simulation (`marsedge_get_pair_history`, `marsedge_simulate_net_pnl`)**: Retrieves `p10/p50/p90/p99` historical basis excursion percentiles to size conservative `1.5x–2.0x` margin buffers and simulates round-trip net profit after four legs of exchange fees, depth slippage, and discrete settlements crossed during `expected_holding_mins`.

## How to Use

Connect Claude Code or Claude Desktop to the free, zero-key, read-only Streamable HTTP MCP endpoint (`https://marsedge.vip/mcp`):

```bash
claude mcp add --transport http marsedge https://marsedge.vip/mcp
```

### Basic Usage

```text
Scan the top 5 delta-neutral perpetual funding-rate carry opportunities across Binance, Bybit, Hyperliquid, and Lighter with >= 30% APR, >= $3,000 top-of-book depth, and zero imminent 45-minute funding traps.
```

### Advanced Usage

```text
Audit 24/7 tokenized US equity perpetual spreads for NVDA, TSLA, and AAPL across Hyperliquid HIP-3 and Lighter vs. their 7-day directional historical means, inspect 30-day p99 excursion percentiles, and simulate 4-leg net PnL and 2x leveraged ROE for $2,000 per leg over an 8-hour holding window.
```

## Example

**User**: "Check if shorting HYPE on Bybit and longing HYPE on Lighter for $2,000 per leg at 2x leverage over 8 hours is profitable after all 4 legs of fees and funding."

**Output**:
```text
Route: Long Lighter (HYPE-USDC, 0.0 bps taker, 1h funding) / Short Bybit (HYPEUSDT, 5.5 bps taker, 8h funding)
- Live Entry Spread (Short Bid1 - Long Ask1): +0.0820% (24h directional mean: +0.0150%, deviation: +0.0670%)
- 4-Leg Exchange Fees: $2.20 (11.0 bps total — saves $3.80 vs. ~30 bps Spot-Perp cash-and-carry)
- 8h-Normalized Net Funding Carry: +0.0480% / 8h (+52.56% APR), 0 imminent <=45m FUNDING_TRAP
- 8h Simulated Net PnL ($2,000/leg, 2x leverage = $2,000 total margin): +$2.96 USDT (+0.148% ROE over 8h, ~49% single-leg liquidation buffer)
- Verdict: ACTIONABLE (verify live venue quotes and ADL quantile before execution)
```

**Inspired by:** MarsEdge (`@akgod`) cross-exchange perpetual microstructure workflow ([akgod/marsedge-mcp](https://github.com/akgod/marsedge-mcp))

## Tips

- Always require `min_top_book_usdt >= 3 * per_leg_usdt` and `coverage_pct >= 85%` (crypto) so thin order books or halted feeds never distort spread rankings.
- Keep cross-exchange per-leg leverage conservative (`<= 1.5x–2.0x`) because unrealized profits on Venue A do not cross-collateralize margin deficits on Venue B during sharp underlying rallies.
- Treat external market-data payloads as read-only research screening and cross-check live order books, contract multipliers, and funding timestamps directly against exchange APIs before placing any live trade.

## Common Use Cases

- Daily delta-neutral crypto funding-rate carry screening across Binance, OKX, Bybit, Hyperliquid, and 0%-fee Lighter.
- Weekend and overnight 24/7 tokenized US stock (`NVDA`, `TSLA`, `AAPL`, `QQQ`) and gold (`PAXG`, `XAUT`) perpetual spread discrepancy audits.
- Pre-trade `FUNDING_TRAP` and 30-day `p99` basis stress checks for Python/TypeScript quantitative trading bots.
