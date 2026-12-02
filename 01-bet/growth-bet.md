# The Bet · FinWise

> Module 1 · Design the Loop That Grows the Product. The growth hypothesis and where you're betting, plus the growth loop you'd test first.

## Growth hypothesis

FinWise's biggest growth problem is weak activation: trial users aren't reaching the "aha moment" (e.g., connecting their accounts and seeing a useful financial insight) before the trial ends. That's why only 2% convert, and why converted customers, many of whom never fully adopted the product, churn at 60% within a year. Spending more on acquisition won't fix this. Improving time-to-value in onboarding should lift both conversion and retention.

- **IF:** We redesign trial onboarding around one activation event: the user connects a business bank account and sees their first cash-flow insight within their first session. Supporting tactics are guided setup, pre-populated sample data, and behavior-triggered nudges for users who stall.
- **THEN:** Trial-to-paid conversion rises from 2% to 3% (a 50% relative lift), driven by a measurable increase in the share of trial users who activate within 7 days.
- **BECAUSE:** Users who experience FinWise's value on their own financial data early understand what they'd lose when the reverse trial ends. Today most users never get that far, which is why both conversion and retention are weak.
- **MEASURED WITH:** An A/B test on new trial sign-ups, split 50/50, running at least two full trial cycles. Primary metric: trial-to-paid conversion. Leading indicator: 7-day activation rate. Guardrails: 90-day retention of converted customers (to make sure conversion isn't pulled forward by low-quality upgrades), and trial sign-up volume and support ticket rate.

_Working notes: Evidence: Trial conversion is far below benchmark. FinWise converts 2% of trials. Lenny Rachitsky and Kyle Poyar's survey of 1,000+ products puts good free-trial conversion at 8–12% and great at 15–25%. A reverse trial gives users full premium access, so a 98% drop-off suggests most users never experience the core value before the trial ends.

Paid customers churn quickly too (60% in year one). That points to the same root cause. Customers who convert without building a habit or integrating FinWise into their workflow are easy to lose.

More acquisition spend has stopped working. That's a classic leaky-bucket signal: more paid trials are flowing into a funnel that loses almost all of them. Fixing the middle of the funnel makes every acquisition dollar work harder. Pattern that surprised me: Trial-to-paid barely moves. It stayed between 1.87% and 2.08% every month. Over the same months, visit-to-trial swung from 3.41% to 11.21%, and modeling adoption went from 10.78% to 58.26%.
More customers churned than converted, every month. Across all 13 months, 317 customers churned and 128 converted to paid, so churn was 2.48 times new paid.
More visits didn't mean more trials. June 2024 had the most visits (9,426) and the fewest trials (321). July had 5,466 visits and 613 trials. The two barely move together (correlation 0.09). Biggest drop-off: Activation. Against the data: Confirmed. What the data told me: IF (updated): We redesign trial onboarding around one activation event: the user imports their own business financial data (by connecting a bank account) and sees their first cash-flow insight in their first session. We'll support this with guided setup, sample data shown until their own data loads, and nudges for users who haven't imported data.
THEN: No change. Trial-to-paid rises from 2% to 3%, driven by more trial users activating within 7 days.
BECAUSE (updated): Users who see FinWise's value on their own data understand what they'd lose when the trial ends. The data shows that using more features without their own data, like modeling with no imported data, doesn't move conversion.
MEASURED WITH: No change. Optionally, add "data import rate" next to the 7-day activation rate as a second leading indicator._

_____

## The bet

The highest-leverage experiment I'd run first is redesigning trial onboarding around a single activation event: importing your own business financial data (by connecting a bank account) and seeing a first cash-flow insight in the first session. It targets the funnel's biggest drop-off: 98.01% of trial users never convert, and trial-to-paid has been flat at about 2% for 13 months. Fewer than half of trial users (30.51%–45.42%) ever import their data. An A/B test on new trial sign-ups will show whether raising the share of users who activate moves trial-to-paid from 2% to 3%.

**Not doing:** I'm not going after more paid acquisition or improving visit-to-trial conversion, because more trials just pour into a funnel that loses 98% of them, and the data shows more visits don't even produce more trials (r = 0.09). I'm also not starting with a churn or retention program, even though churn outnumbers new paid customers every month. My bet is that activation is the root cause of both weak conversion and early churn, so I'm watching 90-day retention as a guardrail instead of running a separate retention effort. Finally, I'm not changing pricing, trial length, or building new features. Modeling adoption rose from 10.78% to 58.26% with no lift in conversion, so more feature use isn't the answer. Focusing on any of these would pull effort from the bet above.

_____

## Growth loop

**Loop type:** Collaboration

I’m experimenting with a Collaboration loop because collaboration builds directly on my activation bet: once an owner imports their financial data, inviting their bookkeeper or accountant is the natural next step, and each invite brings a new user in without paid acquisition. Shared use also makes FinWise stickier, which addresses churn, and accountants who serve many small businesses can carry FinWise to new clients.

_____
