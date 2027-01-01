# Tascovant Verify — developer discovery pilot

**Concept validation · free · no live Verify endpoint or commercial payments.**

Tascovant Verify is a proposed quality-checking layer for AI agents and applications that generate currency conversion claims. It would produce a machine-readable record explaining whether a claim matches a dated reference-rate observation and its stated calculation rules, rather than merely returning another rate.

## Initial use case

A developer building an expense-reporting, reconciliation, or agent-output validation workflow receives an amount, currency pair, claimed result, observation date, and source. Before accepting the output, the developer wants to detect incorrect arithmetic, reversed pairs, missing or stale dates, or unsupported provenance.

The proposed checks are:

- Verify arithmetic against a named reference observation and explicitly stated rounding policy.
- Check direction, amount, and currency consistency.
- Distinguish stale, unavailable, or unverified source evidence from a demonstrated mismatch.
- Return a structured result and evidence so the application can decide what to do. Do not silently substitute a rate.

## Illustrative response (synthetic data, not a live quote)

Suppose an agent claims EUR 125 converts to USD 140.00 using a synthetic reference observation of 1.1000 USD/EUR. With a two-decimal rounding policy, the expected result is 137.50, so the claim differs by 2.50 USD.

```json
{
  "status": "mismatch",
  "scope": "arithmetic_only",
  "fixture": true,
  "source_amount": "125.00",
  "source_currency": "EUR",
  "target_currency": "USD",
  "claimed_amount": "140.00",
  "reference": {
    "source": "synthetic_example_not_market_data",
    "observation_date": "2026-12-30",
    "quote_per_base": "1.1000"
  },
  "rounding": {"mode": "half_up", "decimal_places": 2},
  "expected_amount": "137.50",
  "difference_claimed_minus_expected": "2.50",
  "checks": {
    "arithmetic": "fail",
    "source_authenticity": "not_checked",
    "freshness": "not_checked"
  }
}
```

A future implementation must obtain reference observations independently before asserting source authenticity, apply an explicit freshness policy that accounts for publication calendars, and distinguish missing evidence from failure. Reference rates are not executable prices. This concept is not financial, tax, investment, or payment advice, nor an audit certification.

## Help shape the pilot

If this could solve a real developer problem, [open a public feedback issue](https://github.com/cshepard-droid/tascovant-api/issues/new?title=Verify%20pilot%20feedback). Please share only non-sensitive information:

1. What workflow needs verification, and how do you check it today?
2. Which checks matter most: arithmetic, source evidence, freshness, or structured results?
3. Would you test a free sandbox using synthetic inputs? If it saved meaningful engineering time, would you consider paying for the service after launch?

Do not post customer records, financial documents, access tokens, or personal information. A feedback issue is not a pilot acceptance, order, or paid commitment. No payment is requested or accepted.

## Related

[Tascovant Data developer pilot](README.md) remains separate. Reference-rate context: [ECB euro foreign exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html).
