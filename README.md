# Awesome Tax-Loss Harvesting [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A practical, curated guide to tax-loss harvesting strategies, wash sale rules, ETF substitution pairs, and Python automation tools for individual U.S. investors.

[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](https://creativecommons.org/publicdomain/zero/1.0/)
![Last Updated](https://img.shields.io/badge/Updated-2026--04-green)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

> **Legal Disclaimer**: This repository is for educational and informational purposes only. Nothing here constitutes tax, legal, or financial advice. Tax laws change; consult a qualified CPA or tax attorney before implementing any strategy discussed here. The IRS has final authority on what constitutes "substantially identical" securities — this remains an area of interpretive uncertainty.

---

## Table of Contents

- [What Is Tax-Loss Harvesting?](#what-is-tax-loss-harvesting)
- [The Wash Sale Rule: A Complete Reference](#the-wash-sale-rule-a-complete-reference)
- [ETF Substitution Pairs](#etf-substitution-pairs)
- [Python Tools & Scripts](#python-tools--scripts)
- [Decision Framework: When to Harvest?](#decision-framework-when-to-harvest)
- [Account Type Considerations](#account-type-considerations)
- [State Tax Considerations](#state-tax-considerations)
- [Robo-Advisors That Offer Automated TLH](#robo-advisors-that-offer-automated-tlh)
- [Academic Research & Further Reading](#academic-research--further-reading)
- [Common Mistakes](#common-mistakes)

---

## What Is Tax-Loss Harvesting?

Tax-loss harvesting (TLH) is the practice of selling an investment that has declined in value to realize a capital loss, then immediately purchasing a similar (but not "substantially identical") investment to maintain market exposure.

**The core benefit**: Capital losses offset capital gains dollar-for-dollar, and up to $3,000 of net losses can offset ordinary income per year. Excess losses carry forward indefinitely.

**Example**:
```
Jan 1: Buy $10,000 of VTI (Vanguard Total Stock Market ETF)
Oct 1: VTI is worth $8,500 → unrealized loss of $1,500
Oct 1: Sell VTI, realizing -$1,500 loss
Oct 1: Immediately buy SCHB (Schwab US Broad Market ETF) — maintains exposure
Result: $1,500 capital loss that can offset gains elsewhere
Tax savings at 15% LTCG rate: $225 in deferred taxes
```

**What TLH does NOT do**: It doesn't eliminate taxes — it defers them. Your cost basis in the replacement security is lower, so the future gain is larger. The benefit is the time value of money on deferred taxes.

**Break-even rule of thumb**: TLH is generally worthwhile when the loss exceeds approximately 5-10× the transaction cost (bid-ask spread + commission).

---

## The Wash Sale Rule: A Complete Reference

IRS Publication 550 defines the wash sale rule. Understanding it precisely is the most important part of tax-loss harvesting.

### Core Definition

You cannot claim a loss on the sale of a security if you purchase a "substantially identical" security within **30 calendar days before OR after** the sale date.

```
The wash sale window: 61 days total
    Day -30        Day 0 (SALE)        Day +30
      |_______________|___________________|
         Cannot buy                Cannot buy
      substantially identical security in this window
```

### What Happens If You Trigger a Wash Sale?

The loss is **not permanently lost** — it is **deferred**:
- The disallowed loss is added to the cost basis of the replacement shares
- The holding period of the original shares carries over to the replacement shares

```python
# Wash sale example
original_purchase = 100  # Cost basis per share
sale_price = 80          # Realized loss: -$20/share (DISALLOWED by wash sale)
replacement_purchase = 82  # Price of substantially identical security bought within 30 days

# Adjusted cost basis of replacement shares:
adjusted_basis = replacement_purchase + (original_purchase - sale_price)
# = 82 + 20 = $102

# When you eventually sell the replacement at $120:
# Gain = $120 - $102 = $18 (the $20 loss is effectively preserved for the future)
```

### "Substantially Identical": What It Means in Practice

This is the most legally ambiguous part. The IRS provides limited guidance. The following is the current (2026) general interpretation — consult a tax professional for your specific situation:

**Clearly substantially identical** (wash sale applies):
- The same stock sold and repurchased
- Call options on the same stock
- Convertible bonds of the same company
- Contracts or options to buy the same stock

**Generally NOT substantially identical** (safe pairs):
- ETFs that track different indices (even if highly correlated)
- Mutual funds vs. ETFs (different structure, typically treated as distinct)
- Individual stocks from different companies in the same sector
- Bond ETFs with different maturities or credit quality

**Gray areas** (seek professional advice):
- Two ETFs tracking the same index from different providers (e.g., VOO and SPLG both track S&P 500) — the IRS has not formally ruled on this, but the conventional tax community typically treats them as NOT substantially identical because they are different funds with different structures
- Leveraged ETFs vs. their underlying

### Wash Sales Across Accounts

**Critical**: The wash sale rule applies **across all accounts you control**, including:
- Multiple taxable brokerage accounts
- Traditional IRA and Roth IRA accounts (as of IRS guidance)
- Accounts held by your spouse

```python
# Example of cross-account wash sale trap:
# Day 0: Sell VTI at a loss in your taxable account
# Day 15: Buy VTI in your Roth IRA (automatic DCA)
# → WASH SALE. Loss disallowed. AND the deferred loss is NOT added to IRA basis
#   (because IRAs don't track cost basis). The loss is PERMANENTLY lost.

# Prevention: Pause automatic investments in retirement accounts during TLH window
```

---

## ETF Substitution Pairs

These pairs are widely used by tax-conscious investors and tax attorneys. They track different indices or use different methodologies, providing similar market exposure while avoiding substantially identical status.

> **Reminder**: The IRS has not published a definitive list of acceptable substitution pairs. These are based on common practice and tax professional consensus as of 2026. Individual circumstances vary.

### U.S. Broad Market (Total Stock Market)

| Harvest From | Replace With | Why Different |
|-------------|-------------|--------------|
| VTI (Vanguard Total Market) | SCHB (Schwab Broad Market) | Different index (CRSP vs. Dow Jones) |
| VTI | ITOT (iShares Core S&P Total) | Different index (CRSP vs. S&P TMI) |
| SCHB | VTI or ITOT | As above |
| ITOT | VTI or SCHB | As above |

### U.S. Large Cap (S&P 500)

| Harvest From | Replace With | Why Different |
|-------------|-------------|--------------|
| VOO (Vanguard S&P 500) | SPLG (SPDR Portfolio S&P 500) | Different fund, different provider |
| IVV (iShares Core S&P 500) | VOO or SPLG | Different fund |
| SPY (SPDR S&P 500) | VOO, IVV, or SPLG | Different fund structure (UIT vs. open-end) |

> **Note**: VOO, IVV, SPY, and SPLG all track the same S&P 500 index. Using them as substitutes is the most common gray area. Most tax practitioners treat them as non-substantially-identical because they are separate legal entities. This remains unresolved by the IRS.

### International Developed Markets

| Harvest From | Replace With | Why Different |
|-------------|-------------|--------------|
| VXUS (Vanguard Total Intl) | IXUS (iShares Core MSCI Total Intl) | Different provider |
| EFA (iShares MSCI EAFE) | VEA (Vanguard FTSE Developed Markets) | Different index (MSCI vs. FTSE) |
| IEFA (iShares Core MSCI EAFE) | SCHF (Schwab International) | Different index |

### Emerging Markets

| Harvest From | Replace With | Why Different |
|-------------|-------------|--------------|
| VWO (Vanguard FTSE EM) | IEMG (iShares Core MSCI EM) | Different index (FTSE vs. MSCI) |
| EEM (iShares MSCI EM, higher cost) | IEMG or VWO | Different structure + cost |

### U.S. Bonds

| Harvest From | Replace With | Why Different |
|-------------|-------------|--------------|
| BND (Vanguard Total Bond) | AGG (iShares Core US Aggregate) | Different provider |
| VBTLX (Vanguard Total Bond Mutual Fund) | BND (ETF) | Different structure |

### REITs

| Harvest From | Replace With | Why Different |
|-------------|-------------|--------------|
| VNQ (Vanguard Real Estate) | SCHH (Schwab US REIT) | Different index (MSCI vs. Dow Jones) |
| IYR (iShares US Real Estate) | VNQ | Different provider |

---

## Python Tools & Scripts

### Script 1: Portfolio Loss Scanner

Scan your holdings for unrealized losses above a threshold, output candidates for tax-loss harvesting.

```python
import yfinance as yf
import pandas as pd
from datetime import date

def scan_tlh_opportunities(
    holdings: dict,  # {ticker: {'shares': float, 'cost_basis': float}}
    min_loss_threshold: float = 500.0,  # Minimum loss in USD to bother harvesting
    min_loss_pct: float = 0.05         # Minimum percentage loss (5%)
) -> pd.DataFrame:
    """
    Scan portfolio holdings for tax-loss harvesting opportunities.

    Args:
        holdings: Dict of {ticker: {'shares': qty, 'cost_basis': price_per_share}}
        min_loss_threshold: Ignore losses smaller than this (USD)
        min_loss_pct: Ignore losses smaller than this percentage

    Returns:
        DataFrame of TLH candidates sorted by loss magnitude
    """
    results = []

    for ticker, position in holdings.items():
        try:
            current_price = yf.Ticker(ticker).fast_info['lastPrice']
            shares = position['shares']
            cost_basis = position['cost_basis']

            market_value = current_price * shares
            book_value = cost_basis * shares
            unrealized_pnl = market_value - book_value
            pnl_pct = unrealized_pnl / book_value

            if unrealized_pnl < -min_loss_threshold and pnl_pct < -min_loss_pct:
                results.append({
                    'Ticker': ticker,
                    'Shares': shares,
                    'Cost Basis/Share': f"${cost_basis:.2f}",
                    'Current Price': f"${current_price:.2f}",
                    'Unrealized Loss': f"${unrealized_pnl:,.0f}",
                    'Loss %': f"{pnl_pct:.1%}",
                    'Tax Savings @15%': f"${abs(unrealized_pnl) * 0.15:,.0f}",
                    'Tax Savings @20%': f"${abs(unrealized_pnl) * 0.20:,.0f}",
                })
        except Exception as e:
            print(f"Warning: Could not fetch price for {ticker}: {e}")

    if not results:
        print("No TLH opportunities found above thresholds.")
        return pd.DataFrame()

    df = pd.DataFrame(results)
    df['_sort'] = df['Unrealized Loss'].str.replace('[$,]', '', regex=True).astype(float)
    df = df.sort_values('_sort').drop('_sort', axis=1)
    df.index = range(1, len(df) + 1)
    return df


# Example usage:
portfolio = {
    'VTI':  {'shares': 50,  'cost_basis': 220.00},  # Bought at $220, now lower
    'VXUS': {'shares': 100, 'cost_basis': 58.00},
    'BND':  {'shares': 80,  'cost_basis': 75.00},
    'AAPL': {'shares': 10,  'cost_basis': 185.00},
}

opportunities = scan_tlh_opportunities(portfolio, min_loss_threshold=200, min_loss_pct=0.03)
print(f"\nTLH Opportunities as of {date.today()}:")
print(opportunities.to_string())
```

### Script 2: Wash Sale Window Tracker

Track which tickers are in their 30-day wash sale window to prevent accidental violations.

```python
from datetime import date, timedelta
import pandas as pd

def check_wash_sale_windows(
    recent_loss_sales: list  # [{'ticker': str, 'sale_date': date, 'loss': float}]
) -> pd.DataFrame:
    """
    Given a list of recent loss sales, compute the wash sale window
    (30 days before and after sale date) and warn about any planned purchases.
    """
    today = date.today()
    results = []

    for sale in recent_loss_sales:
        ticker = sale['ticker']
        sale_date = sale['sale_date']
        window_start = sale_date - timedelta(days=30)
        window_end = sale_date + timedelta(days=30)
        days_remaining = (window_end - today).days

        if today <= window_end:
            status = f"⚠️  ACTIVE — {days_remaining} days remaining"
        else:
            status = "✅ Window closed"

        results.append({
            'Ticker': ticker,
            'Sale Date': sale_date,
            'Loss': f"${sale['loss']:,.0f}",
            'Window Start': window_start,
            'Window End': window_end,
            'Status': status
        })

    return pd.DataFrame(results)


# Example
recent_sales = [
    {'ticker': 'VTI',  'sale_date': date(2026, 3, 15), 'loss': -1500},
    {'ticker': 'VXUS', 'sale_date': date(2026, 3, 20), 'loss': -800},
    {'ticker': 'BND',  'sale_date': date(2025, 12, 10), 'loss': -600},  # Expired
]

windows = check_wash_sale_windows(recent_sales)
print(windows.to_string(index=False))

# Output:
# Ticker   Sale Date     Loss Window Start  Window End                   Status
#    VTI  2026-03-15  $-1,500  2026-02-13  2026-04-14  ⚠️  ACTIVE — 6 days remaining
#   VXUS  2026-03-20    $-800  2026-02-18  2026-04-19  ⚠️  ACTIVE — 11 days remaining
#    BND  2025-12-10    $-600  2025-11-10  2026-01-09               ✅ Window closed
```

### Script 3: Annual Tax-Loss Harvesting Report

```python
import pandas as pd

def generate_tlh_summary(
    trades: pd.DataFrame  # Columns: date, ticker, action, shares, price, gain_loss
) -> dict:
    """
    Summarize tax-loss harvesting activity for the year.
    Compute net capital gains/losses by short-term vs. long-term.
    """
    trades['date'] = pd.to_datetime(trades['date'])
    losses = trades[trades['gain_loss'] < 0].copy()
    gains = trades[trades['gain_loss'] > 0].copy()

    total_losses = losses['gain_loss'].sum()
    total_gains = gains['gain_loss'].sum()
    net = total_losses + total_gains

    # $3,000 ordinary income deduction
    ordinary_income_offset = min(abs(min(net, 0)), 3000) if net < 0 else 0
    carryforward = abs(net) - 3000 if net < -3000 else 0

    return {
        'Total Realized Gains': f"${total_gains:,.0f}",
        'Total Realized Losses': f"${total_losses:,.0f}",
        'Net Capital Gain/Loss': f"${net:,.0f}",
        'Ordinary Income Offset': f"${ordinary_income_offset:,.0f}",
        'Loss Carryforward': f"${carryforward:,.0f}",
        'Est. Tax Savings @15% LTCG': f"${abs(min(net, 0)) * 0.15:,.0f}",
    }
```

---

## Decision Framework: When to Harvest?

### Rule 1: The Minimum Loss Threshold

Don't harvest trivial losses. The benefit must exceed the friction:

```
Minimum worthwhile loss = max(
    $200,                          # Absolute floor (bid-ask spread + time cost)
    transaction_cost × 10,         # 10× breakeven on friction
    loss × effective_tax_rate × discount_factor   # Must beat cost of complexity
)
```

**Practical guideline**: Most practitioners suggest a minimum of $500-1,000 per position and at least a 5% unrealized loss before bothering.

### Rule 2: Year-Round vs. Year-End Harvesting

| Approach | Pro | Con |
|----------|-----|-----|
| **Opportunistic (year-round)** | Captures losses immediately; doesn't require market timing | Requires monitoring; may interfere with rebalancing |
| **Year-end (Oct-Dec)** | Predictable; easy to plan | Miss losses that recover before December |
| **Hybrid (quarterly + year-end)** | Best of both | Most monitoring overhead |

**Research finding**: Vanguard's analysis (2020) found that continuous monitoring captures significantly more losses than year-end-only harvesting, particularly in volatile years. The 2022 bear market provided substantial TLH opportunities for investors monitoring continuously.

### Rule 3: Consider the Holding Period Before Selling

If you're close to the long-term capital gains threshold (1 year), waiting may make sense:

```
Short-term capital gain rate (2026): ordinary income rate (up to 37%)
Long-term capital gain rate (2026): 0%, 15%, or 20% depending on income

If you have a loss that is currently short-term:
  → The saved taxes are at your ordinary income rate (higher)
  → Harvesting NOW is more valuable than waiting

If you have a gain that is currently short-term and close to 1-year mark:
  → Consider waiting to convert to long-term before triggering gains
```

### Flowchart

```
Is the unrealized loss > $500 and > 5% of position value?
  └─ NO → Skip, not worth the friction
  └─ YES →
      Is a "not substantially identical" substitute available?
        └─ NO → Cannot harvest without abandoning exposure
        └─ YES →
            Are you in the wash sale window for this ticker (30-day lookback)?
              └─ YES → Cannot harvest until window expires
              └─ NO →
                  Do you have capital gains to offset, OR income > $0 this year?
                    └─ YES → Harvest. Sell and immediately buy substitute.
                    └─ NO → Still harvest — losses carry forward indefinitely.
```

---

## Account Type Considerations

| Account Type | TLH Applicable? | Notes |
|-------------|-----------------|-------|
| Taxable brokerage | ✅ Yes | Primary account for TLH |
| Traditional IRA | ❌ No | No capital gains tax inside IRA |
| Roth IRA | ❌ No | Tax-free growth; losses have no tax benefit |
| 401(k) / 403(b) | ❌ No | Tax-deferred; no capital gains recognition |
| HSA | ❌ No | Tax-free for qualified medical expenses |

**Key implication**: Only taxable accounts benefit from TLH. Focus your tax-inefficient assets (bonds, REITs, actively managed funds) in tax-advantaged accounts, and hold tax-efficient assets (broad index ETFs) in taxable accounts where TLH can be applied.

---

## State Tax Considerations

Federal TLH rules apply universally, but state taxes vary significantly:

| State | Capital Gains Treatment | TLH Impact |
|-------|------------------------|-----------|
| California, NY, NJ | Tax gains as ordinary income | Highest TLH benefit (rates up to 13.3%) |
| Texas, Florida, Nevada | No state income tax | Federal TLH only; still beneficial |
| Most other states | Flat or graduated rate on gains | Moderate additional benefit |

For California residents: The high state income tax rate means TLH can save up to 13.3% in state taxes on top of federal taxes — making TLH particularly valuable.

---

## Robo-Advisors That Offer Automated TLH

If managing TLH manually is too complex, these platforms automate it (in exchange for management fees):

| Platform | Min Investment | Annual Fee | TLH Threshold |
|----------|---------------|-----------|---------------|
| Betterment | $0 | 0.25% | Daily monitoring |
| Wealthfront | $500 | 0.25% | Daily monitoring |
| Schwab Intelligent Portfolios Premium | $5,000 | 0.28% | Daily monitoring |
| Vanguard Digital Advisor | $3,000 | 0.20% | Ongoing |
| Fidelity Go | $0 | 0% under $25k | Limited |

**Important caveat**: Robo-advisor TLH uses their own proprietary substitute securities. Verify you're comfortable with the substitutes they choose (and that they don't trigger wash sales with your other accounts).

---

## Academic Research & Further Reading

- **Berkin & Ye (2003)**: "Tax Management, Loss Harvesting, and HIFO Accounting" — Journal of Financial Planning. Foundational analysis of TLH value.
- **Vanguard (2020)**: "Putting a value on your value: Quantifying Vanguard Advisor's Alpha" — estimates TLH adds ~0.52% annually in favorable conditions.
- **Stein & Narasimhan (1999)**: "Of Taxes and Tails" — early academic work on optimal TLH timing.
- **Jeffrey & Arnott (1993)**: "Is Your Alpha Big Enough to Cover Its Taxes?" — why tax management matters as much as alpha generation.

---

## Common Mistakes

1. **Triggering a wash sale in a retirement account** — permanently loses the deduction.
2. **Forgetting to pause automatic investments** — your robo-advisor or DCA plan may buy the sold security within 30 days.
3. **Harvesting very small losses** — transaction costs and complexity outweigh tiny tax benefits.
4. **Harvesting a short-term loss when you have short-term gains** — this is correct and beneficial. Many investors mistakenly only look at their long-term positions.
5. **Not tracking the substitute's holding period** — the clock resets on the new position (for long-term vs. short-term classification on future gains).
6. **Harvesting in December without considering January Effect** — stocks often rebound in January; you may miss gains by being in the substitute.
7. **Over-complicating your portfolio** — TLH isn't worth holding 15 ETFs if you only have a $20,000 portfolio. Complexity has a cost.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions especially welcome for:
- ETF pairs that have been formally reviewed by tax attorneys
- Non-U.S. tax-loss harvesting rules (Australia, Canada, UK)
- Python scripts for specific brokers' CSV export formats

---

## License

[CC0 1.0 Universal](LICENSE) — Public domain.

*Tax laws change. Verify current rules with IRS.gov and a qualified tax professional.*
