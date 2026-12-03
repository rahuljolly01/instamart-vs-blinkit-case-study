# Instamart vs Blinkit: Path to Contribution-Margin Breakeven

How can Swiggy Instamart's product move toward breakeven without slowing growth?

**Product case study**  ·  Independent work, built entirely from public
disclosures

---

## The one-minute version

Blinkit does roughly three times Instamart's net order value and makes a small
positive margin on it, while Instamart loses about 13.6% of net order value.
But the two companies do not report the same metrics, so the first task was to
restate Instamart's numbers onto Blinkit's denominator.

Then: decompose net order value into users, orders per user, and value per
order. Users and orders are both compounding at over 20%. Value per order grew
4.3%. So Instamart's growth is almost entirely volume — and because delivery
cost is largely fixed per trip, volume-led growth does not improve margin.

The recommendation is basket size, because it is the only lever that improves
margin without a demand cost. The repository contains the analysis, a one-page
PRD and an experiment design for a cart-stage basket-building feature.

## Why the restatement is the point

Most case studies on this topic compare the headline numbers as published. That
comparison is wrong:

- Swiggy leads with **gross** order value; Eternal leads with **net**.
- Instamart's headline profitability metric is **contribution margin**;
  Blinkit's is **adjusted EBITDA**.

Comparing them as published overstates Instamart's scale and flatters its
margin. Noticing that before comparing is the single thing this analysis turns
on.

| | As published | Restated on a common basis |
|---|---|---|
| Instamart profitability | −9.7% (of GOV) | **−13.6%** (of NOV) |
| Blinkit profitability | +0.9% (of NOV) | +0.9% (of NOV) |

## Sources

| Document | Date |
|---|---|
| Swiggy Limited, Q2 FY27 Shareholders' Letter | 22 October 2026 |
| Eternal Limited, Q2 FY27 results and shareholders' letter | 21 October 2026 |

No internal data from either company is used anywhere in this project. Figures
marked *derived* are my own calculation from reported numbers, with the method
stated each time.

## The decomposition

| Metric (Instamart, Q2 FY27) | Value | YoY | Reading |
|---|---|---|---|
| Monthly transacting users | 14.8 Mn | +23% | Acquisition is working |
| Orders in the quarter | 130.3 Mn | +29.3% | Frequency is working |
| Net average order value | ₹506 | +4.3% | **Basket is not growing** |
| Net order value | ₹6,594 Cr | +34.8% | Growth is volume-led |
| Adjusted EBITDA | −₹895 Cr | — | −13.6% of net order value |

Orders per user per month work out to 2.93 (130.3 ÷ 14.8 ÷ 3, derived). Users
are ordering more often from a basket that is essentially the same size as a
year ago.

Delivery, packaging, rider time and in-store picking are costs of a *trip*, not
costs of a rupee of basket. An extra order brings those costs with it. An extra
₹15 inside an existing basket brings almost none of them.

## Diagnosis: three hypotheses, tested against the disclosures

**Supported — store throughput.** Blinkit reports ₹9.02 lakh of net order value
per store per day. The same calculation on Instamart's exit store count gives
roughly ₹5.8 lakh (₹6,594 Cr ÷ 1,240 stores ÷ 92 days, derived) — about a third
lower. Blinkit also added 308 stores in the quarter to Instamart's 69.

**Supported — the basket is not growing.** Orders grew 29.3% while net average
order value grew 4.3%, from ₹485 to ₹506.

**Cannot be tested — discount intensity.** The gap between Instamart's gross and
net order value is ₹2,636 Cr, or 28.6% of GOV. That looks high, but Blinkit
publishes no GOV, so there is nothing to compare it to. Treating this as a
competitive weakness would be an assumption, not a finding — so it stays in the
deck as an untestable hypothesis.

That third card is deliberate. Saying plainly that a hypothesis cannot be tested
is stronger than inventing a number for it.

## Recommendation

A cart-stage feature that prompts users to complete their basket before
checkout: relevant complements, one-tap add, and a visible progress indicator
toward the free-delivery threshold.

Target: **+₹15 net average order value** (roughly 3%), which at current order
volume is approximately **₹195 Cr of additional net order value per quarter**
with no additional delivery trips. Each ₹1 of net AOV is about ₹13 Cr of
quarterly net order value.

**Why this lever and not another.** Cutting discount depth improves margin by
suppressing demand, which Instamart cannot afford while trailing a competitor
growing at 79.3% from three times the base. Expanding the store network worsens
the per-store productivity gap in the short term and adds fixed cost immediately
while demand builds slowly. Basket size is the only lever in the decomposition
that is both underperforming and improvable without touching price, supply or
the delivery promise.

## Contents

```
Instamart vs Blinkit - Closing a 14.5-Point Margin Gap.pdf
    the case study deck: restatement, decomposition, diagnosis,
    recommendation, experiment design and sources

PRD_Complete_Your_Basket.docx
    one-page PRD for the recommended cart-stage feature
```

## Limitations

- Everything here is from public quarterly disclosures. No internal data, no
  user research, no access to cost structure beyond what is reported.
- The per-store comparison is the weakest number: it uses quarter-end store
  counts as a proxy for capacity through the quarter, and the store base behind
  Blinkit's reported figure is not stated. The two are indicative, not exact.
- One quarter. Quarterly figures move, and a single quarter is a weak basis for
  a structural claim.
- The product recommendation is reasoned from public numbers, not validated with
  users. It is a hypothesis with an experiment attached, not a finding.

I am not affiliated with Swiggy or Eternal.
