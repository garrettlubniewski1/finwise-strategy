# The Signals · FinWise

> Module 4 · Pick the Metric the Hypothesis Needs. The data pattern you found and the indicators you'll steer by.

## Leading indicators

**Biggest drop-off stage (Module 1):** Activation. 98.01% of trial users never convert (6,296 of 6,424), and trial-to-paid stayed flat at 1.87–2.08% for 13 months.

**Leading indicator 1: 7-day activation rate.** The share of new trial users who connect a business bank account and view their cash-flow snapshot within 7 days of sign-up.
It moves the North Star because, based on my Module 1 findings, the funnel breaks at activation. Fewer than half of trial users (30.51–45.42%) ever import their own data, and feature use alone didn't help: modeling adoption rose from 10.78% to 58.26% with no lift in conversion. Users who see their own cash position early understand what they'd lose when the reverse trial ends, so a higher 7-day activation rate should show up within weeks as more paid conversions, well before revenue moves.

**Leading indicator 2: Weekly check-in rate.** The share of new paying customers who complete their weekly cash check-in in at least 3 of their first 4 weeks.
It moves the North Star because, based on my Module 1 findings, FinWise loses customers faster than it gains them: more churned than converted in every month (317 vs. 128), and 60% churn within a year. That churn looks value-related, not price-related. Months with heavier modeling use had more churn (34 vs. 20 a month) and shorter sessions (about 7.8 vs. 11.4 minutes), which points to shallow use rather than a habit. A customer who checks their cash weekly in their first month has built the habit that keeps FinWise in their routine. That makes this an early warning for the 12-month churn number, which otherwise takes a year to read.

## Lagging indicators

**Trial-to-paid conversion rate** (target: 2% to 3%) and **12-month paid retention** (today 40%). Together they confirm the strategy worked: more trial users becoming paying customers, and more of those customers still paying a year later. Both feed ARR, which today is $10M. They take weeks (conversion) to a year (retention) to read, which is why the two leading indicators above are what I'd steer by week to week.

## The data pattern

**Pattern in each metric:**

| Metric | Pattern | What I saw |
|---|---|---|
| Trial-to-Paid Conversion Rate | Ceiling | Flat at about 2% (1.87–2.08%) for all 13 months |
| Financial Modeling Feature Usage % | Unclear | Climbs from about 11% to 58% with two sharp drops (Apr→May, Sep→Oct) |
| Get Started Import Feature Usage % | Ceiling | Moves between about 30% and 45% but never breaks 45% |
| Average Session Duration | Cliff | Holds at 11–14 minutes Dec–Jun, then drops to 7.0 in Jul and 5.1 in Aug |
| Average Sessions Per User | Unclear | Dips from 9 to 3 by Jan, then climbs back to 9 |

**Does the leading indicator move with trial-to-paid conversion?** No. I used Get Started Import Feature Usage % as the activation signal in this data. When it went up, conversion stayed flat. Import usage dropped to about 30% in early 2024 and rose to about 45% by mid-to-late 2024, but trial-to-paid held between 1.87% and 2.08% the whole time. The correlation between the two is about zero. June shows it clearly: import was near average (39.88%), but conversion hit its lowest point (1.87%). So importing data alone doesn't predict conversion. Getting data in is a setup step, not the value moment. These are monthly averages, so I'd confirm with user-level data comparing trial users who reached the cash-flow snapshot against those who only imported.

**Updated hypothesis:** I now believe FinWise's biggest growth opportunity is turning data import into an immediate, useful cash-flow insight during the trial, so users see value on their own numbers before the reverse trial ends, and the leading indicator I would focus on is Activation because conversion has sat at a 2% ceiling for 13 months, and neither raw feature usage (modeling) nor raw data import moved it. Activation has to be defined as reaching the value moment (importing data *and* viewing the cash-flow snapshot within 7 days), not completing a setup step, and that is the behavior my onboarding redesign is built to increase.
