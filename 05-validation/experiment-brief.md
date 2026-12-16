# The Validation · FinWise

> Module 5 · Run Advanced Experiments Beyond A/B Testing. The experiment brief that tests the bet.

## Method

**A/B test.** A standard A/B test fits because there's one clear variable (the redesigned onboarding vs. today's trial) and I need a clean causal read on whether it moves 7-day activation and trial-to-paid conversion. Each trial user gets their own onboarding independently, so there's no spillover between groups. I'm leaving the accountant-invite step out of this test, because one accountant could serve businesses in both groups and blur the result. Losing conversions during the test costs little because the control is today's experience, so a more complex method like a bandit or geo-test isn't needed.

## Hypothesis + primary metric

**Hypothesis:** If we show new trial users a guided bank-connect flow that ends on their own cash-flow snapshot for all new trial sign-ups (split 50/50), we expect to see the 7-day activation rate go up.

**Primary metric:** 7-day activation rate: the share of new trial users who connect a bank and view their cash-flow snapshot within 7 days.

**Success threshold:** a 20% relative lift in 7-day activation (e.g., about 40% to 48%). That lift is worth shipping and big enough to plausibly carry trial-to-paid from 2% to 3%.

## Guardrail + read date

- **Guardrail:** trial-to-paid must not fall below control, and support tickets per new trial must not rise more than 10%.
- **Read date:** 10 weeks after launch (about 600 trials per arm), no earlier. Check trial-to-paid again at 14 weeks. FinWise gets about 500 trials a month: activation needs about 1,200 trials to detect the lift, while trial-to-paid alone would need about 7,600 (more than a year of traffic), which is why activation is the primary metric.

## Next moves

- **If it clears the threshold:** roll it out to all trials, keeping a 10% holdout on the old onboarding for 6–12 months to measure the long-term effect on 12-month retention. Then test the accountant-invite (Collaboration) loop next.
- **If it doesn't:** find where users drop (bank connect or the snapshot), then test a lighter first step, like a CSV upload or a sample-data snapshot.
