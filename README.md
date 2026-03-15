# PM Bot v4 Scanner — Polymarket-Native Edge Scanner

**The fundamental shift: We no longer just predict direction. We measure our EDGE against the Polymarket orderbook odds.**

> Only bet when: `ourProbability > pmOdds + fees`

## What Makes v4 Different

### v1-v3: Confidence-Based Prediction
- Calculate confidence from TA + oracle + velocity
- Trade when confidence ≥ threshold
- Hope the prediction is correct
- **Problem:** Betting blind against unknown market odds

### v4: Edge-Based Market Making
- Calculate OUR probability from all signals
- Fetch LIVE Polymarket orderbook odds
- **Only trade when: ourProbability > pmOdds + fees**
- **Advantage:** Only bet when we have PROVEN edge vs market

## The Six Innovations

### 1. PM Market Discovery (Gamma API)
- Auto-discover active 5m/15m UP/DOWN markets for BTC and ETH
- Deterministic slug generation from timestamps
- Extract token_ids for UP and DOWN outcomes
- Get current market odds as baseline

### 2. PM Odds Fetching (CLOB API)
- Live orderbook: best bid/ask for UP and DOWN tokens
- Midpoint calculation (implied probability)
- Spread analysis (wide spread = low market confidence)
- Orderbook depth imbalance (shows crowd sentiment)

### 3. Edge Calculation (The Core)
```javascript
ourProbability = f(oracleGap, velocity, TA, regime)
pmImpliedProb = midpoint price of UP token
edge = ourProbability - pmImpliedProb

// ONLY TRADE IF:
edge > minEdge (5%)  // Covers ~2% fees + slippage
```

**Skip Conditions:**
- Edge < 5% (not enough to cover fees)
- PM odds > 88% (already priced in)
- PM odds < 12% (too extreme)
- Kelly criterion says not worth betting

### 4. Flash Crash Detection
- Ring buffer: 30 PM odds snapshots (5 min history)
- Detects: UP odds drop >12 cents in 15 seconds
- While Bybit price barely moved
- **Mean reversion play:** PM orderbook overreacts to small moves
- **Bonus:** +20 confidence points for flash crash trades

### 5. Kelly Criterion Bet Sizing
```javascript
f = (p*b - q) / b
// where: p = ourProb, b = payout odds, q = 1-p
```
- Fractional Kelly: 25% (conservative)
- Max bet: 10% bankroll
- Min bet: 1% (below = skip)
- **Outputs recommended bet size per edge**

### 6. Keeps All v3 Features
- ✅ Pyth Network Oracle (sub-second data, no rate limits)
- ✅ Price Velocity Projection (30s/60s/120s windows)
- ✅ Optimal Entry Timing (120-180s sweet spot before settlement)

## Example: Why v4 is Better

### Scenario 1: No Edge (v3 would trade, v4 skips)
```
Our model:     70% probability UP
PM market:     75% odds for UP
v3 decision:   TRADE (70% confidence ✓)
v4 decision:   SKIP (edge = -5%, we have NO advantage)
```

### Scenario 2: Strong Edge (both trade, but v4 sizes optimally)
```
Our model:     65% probability UP
PM market:     55% odds for UP
Edge:          +10% (way above 5% minimum)
Kelly sizing:  Bet 6.2% of bankroll
v4 decision:   TRADE with conviction ✓✓
```

**This is the difference between "guessing direction" and "professional market-making edge trading."**

## Configuration

```javascript
edge: {
  minEdge: 0.05,        // 5% minimum (covers fees + slippage)
  strongEdge: 0.12,     // 12%+ = high conviction
  maxOdds: 0.88,        // Don't buy if already 88% priced
  minOdds: 0.12,        // Don't buy extreme longshots
}

flashCrash: {
  dropThreshold: 0.12,  // 12 cent drop = crash detected
  lookbackMs: 15_000,   // Over 15 seconds
  recoveryBonus: 20,    // Extra confidence points
}

kelly: {
  fraction: 0.25,       // 25% Kelly (conservative)
  maxBetPct: 10,        // Never bet >10% of bankroll
  minBetPct: 1,         // Skip if Kelly says <1%
}
```

## Output Format

Each signal includes:

```javascript
{
  "event": "BTC 15m UP",
  "side": "UP",
  "pmSlug": "will-btc-close-above-71500-at-2130",
  
  // PM Market Data
  "pmOdds": { "up": 0.875, "down": 0.125 },
  "pmSpread": 0.02,
  "pmOrderbook": {
    "bidDepth": 1234,
    "askDepth": 567,
    "imbalance": 0.37
  },
  
  // Our Probability Estimates
  "probUp": 0.68,
  "probDown": 0.32,
  
  // Edge Calculation
  "upEdge": 0.055,      // 5.5% edge on UP
  "downEdge": -0.195,   // -19.5% edge on DOWN (don't bet)
  "bestEdge": 0.055,    // Best available edge
  
  // Kelly Sizing
  "kelly": {
    "kellyPct": 11.2,          // Full Kelly formula result
    "recommendedPct": 8.4,     // Fractional Kelly (25%)
    "edge": 0.055,
    "worthBetting": true
  },
  
  // Flash Crash Detection
  "flashCrash": {
    "side": "UP",
    "drop": 0.14,        // 14 cent drop detected
    "from": 0.89,        // From 89%
    "to": 0.75,          // To 75%
    "type": "flash_crash"
  },
  
  // Skip Logic
  "skipTrade": false,
  "skipReason": null
}
```

## Strategic Focus

**Coins:** BTC + ETH only (most liquid PM markets)  
**Timeframes:** 5m and 15m  
**Why:** Better orderbook depth, tighter spreads, more reliable odds

## Performance Expectations

| Metric | v3 Target | v4 Target |
|--------|-----------|-----------|
| Win Rate | 65%+ | 70%+ |
| Key Metric | Win Rate | **ROI per bet** |
| Strategy | Velocity-based | Edge-based |
| Trade Frequency | Higher | Lower (quality over quantity) |

**With 5% minimum edge requirement, v4 trades LESS but WINS MORE per trade.**

## Usage

```bash
node pm-scanner-daemon-v4.cjs
```

**Outputs:**
- `public/pm-signals.json` — Scanner signals with edge data
- Updates every 10 seconds
- Auto-fetches PM market data via Gamma + CLOB APIs

## Dependencies

- `ccxt` — For Bybit OHLCV data
- Node.js built-in `fetch` — For Pyth, CoinGecko, Gamma, CLOB APIs
- No external API keys required (Pyth + CoinGecko free tiers)

## API Endpoints Used

| API | Purpose | Rate Limit |
|-----|---------|------------|
| Pyth Hermes | Oracle prices (primary) | No limit |
| CoinGecko | Oracle prices (fallback) | ~30 calls/min |
| Gamma API | PM market discovery | No limit |
| CLOB API | Live orderbook data | No limit |

## License

MIT

## Version History

**v4** (Current) — Polymarket-Native Edge Scanner
- PM market discovery + live odds fetching
- Edge calculation: only bet when +EV vs market
- Flash crash detection (mean reversion plays)
- Kelly criterion bet sizing
- Focus: BTC+ETH only (most liquid)

**v3** — Pyth Oracle + Velocity Projection
- Pyth Network oracle (sub-second data)
- Price velocity projection (30s/60s/120s)
- Optimal entry timing (120-180s sweet spot)

**v2** — Market Regime Weighting
- Oracle gap as primary signal
- Regime as weight (not hard gate)
- RANGING can trade with penalty

**v1** — Initial Release
- Hard regime gates
- CoinGecko only
- Static TA lookbacks

---

**Created by:** Bram Bollen  
**Repository:** https://github.com/bramjzbollen/PM-Bot-v4-Scanner  
**Related:** [PM Dedicated Scanner (v1-v3)](https://github.com/bramjzbollen/PM-dedicated-scanner)
