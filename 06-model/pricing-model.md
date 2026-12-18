# The Model · FinWise

> Module 6 · Validate a Pricing Model Before Committing. The pricing recommendation memo for FinWise.

## Stage + model

- **Stage:** Stage 1: Value Creation.
- **Why this stage:** FinWise has product-market fit with a core group of customers, but value isn't proven for most users. 98% of trial users never convert, and conversion has held at about 2% for 13 months. 60% of paying customers leave within a year, and churn looked value-related, not price-related: revenue per customer was flat while churn rose in heavy-feature months. Most users never reach the moment where FinWise proves its worth (their own cash flow), so a structural pricing change now would reprice a product most users haven't experienced yet.
- **Model:** Subscription. Retention is FinWise's main growth lever (60% first-year churn), and the product's value is recurring: owners need to know their cash position every week.
- **Pricing bet:** Is packaging matched to value? The free/paid line should sit where users start needing more.

## Recommendation

When the reverse trial ends, downgraded users keep a free, read-only view of their current cash balance from their connected bank. The paid plan holds what compounds over time: the weekly cash check-in, the 30-day cash forecast with payroll and bill alerts, the weekly cash move, and accountant sharing. This applies to new trial users at the end of their trial; existing customers and list prices don't change. FinWise gives up some upgrades from users who would have paid just to keep seeing their balance, and lets more free users keep a bank connection at some data cost. In return, users stay connected, see value every time they open the app, and hit the paywall at the point they need forecasting and alerts.

## Model signal

- **Leading indicator it should move:** Weekly check-in rate (share of new paying customers who complete the weekly cash check-in in at least 3 of their first 4 weeks). If the packaging works, it rises as paid users build the weekly habit, and upgrades from free cluster at the forecast and check-in paywall. 7-day activation should hold steady or rise, since the free tier keeps users connected after the trial.

## Memo

**To:** FinWise leadership
**From:** Garrett Lubniewski, Senior PM
**Re:** Pricing recommendation: repackage the paywall around the weekly cash habit

**Recommendation.** Keep subscription pricing and current list prices. Change what sits behind the paywall: after the reverse trial, free users keep a read-only view of their current cash balance, and the paid plan holds the weekly cash check-in, 30-day forecast with payroll and bill alerts, weekly cash moves, and accountant sharing.

**Why now, and why not a price change.** FinWise is still in the value-creation stage. 98% of trial users never convert, conversion has sat at about 2% for 13 months, and 60% of paying customers churn within a year. Our data points to a value gap, not a price problem: revenue per customer is flat, and churn rose in months with heavier feature use but shorter sessions. Raising or restructuring prices now would reprice a product most users haven't experienced. Packaging is the lever that fits this stage.

**Why this line.** Today, users who don't convert lose their connection to FinWise entirely. Keeping the cash balance free keeps them connected to their own data. The paywall then sits where value compounds: knowing whether you'll cover payroll next month, every week. This pairs with our activation experiment (Module 5) and the weekly check-in mechanic (Module 3).

**What we give up.** Some upgrades from users who'd pay only to see their balance, and the cost of supporting more connected free users.

**How we'll know.** Leading: weekly check-in rate (3 of first 4 weeks) rises among new paid users, and upgrades cluster at the forecast paywall. Lagging: trial-to-paid (target 3%, from 2%) and 12-month retention (40% today). Validate with an A/B test on new trials before rolling out.

**Decision needed.** Approve a test of the new packaging on new trial users, run after the activation experiment reads out.
