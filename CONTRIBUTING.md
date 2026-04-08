# Contributing to Awesome Tax-Loss Harvesting

Tax laws change. This is one of the most important reasons to contribute — keeping this guide current and accurate protects people from acting on outdated information.

## Most Valuable Contributions

**High priority**:
- **Legal/regulatory updates**: IRS rulings, court cases, or official IRS guidance that affects wash sale interpretation. Include the source URL and effective date.
- **ETF pair updates**: New ETF pairs that have been evaluated by tax professionals, or removal of pairs where index convergence has occurred (e.g., two ETFs now tracking the same index after a merger).
- **State tax information**: Non-US tax systems (Canada, Australia, UK) or updates to US state-specific treatment.
- **Python script improvements**: Bug fixes or improvements to the automation scripts.
- **New broker integration**: Scripts to parse tax lot data from major brokers (Fidelity, Schwab, Vanguard CSV exports).

**Also welcome**:
- New research citations with direct links (SSRN, journal, or institutional research site)
- Clarifications of confusing rule descriptions

## What We Do Not Accept

- Specific investment recommendations (which ETFs to buy/sell)
- Content that sounds like tax advice for specific situations
- ETF pairs where the "not substantially identical" status is highly disputed without explicit disclosure of that uncertainty
- Promotional content for paid tax software or robo-advisors without disclosure
- Political commentary on tax policy

## The Legal Sensitivity Standard

This repository touches on areas where errors can have real financial consequences for readers. All contributions must:

1. **Cite sources** — IRS publication numbers, revenue rulings, or peer-reviewed research. Do not state legal conclusions without a source.
2. **Use hedging language where appropriate** — "the conventional interpretation is..." or "most tax practitioners treat this as..." is more accurate than stating contested points as settled fact.
3. **Flag uncertainty explicitly** — if something is a gray area, say so.
4. **Include the date** — tax guidance has an effective date; always note when information applies.

## ETF Pair Verification

When adding or updating ETF pairs, provide:
- The indices each ETF tracks (fund prospectus link)
- Why they are generally considered not substantially identical (different index family, different fund structure, etc.)
- Date verified
- A note if this pair is more contested than others

Do NOT add pairs based solely on your own conclusion. Cite at least one tax attorney, CPA source, or established tax publication that has discussed the pair.

## Pull Request Process

1. Fork and create a branch with a descriptive name (`update-wash-sale-ira-rule`, `add-uk-tlh-section`)
2. Include source citations in the PR description
3. If your change involves legal interpretation, note your background (e.g., "I'm a CPA" or "I'm a layperson who found this source")
4. Changes to the legal content sections will be reviewed more carefully and may take longer

## Code Contributions

For Python scripts:
- Test with Python 3.10+
- Avoid dependencies beyond pandas, yfinance, and the standard library where possible
- All financial calculations should be clearly commented
- Include a disclaimer comment at the top of any script that computes tax-related figures

## Reporting Outdated Information

Open an issue with:
- The specific claim that is outdated
- The source showing the current rule
- The effective date of the change

Legal citations in the format: "IRS Rev. Rul. XXXX-XX" or "IRS Publication XXX, Page X, Last updated [year]".

## Disclosure Policy

If you are affiliated with a company (robo-advisor, tax software, brokerage) whose product is mentioned in or could benefit from changes to this repository, disclose this in your PR.
