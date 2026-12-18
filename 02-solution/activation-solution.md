# The Solution · FinWise

> Module 2 · Optimize Acquisition and Activation Flows. The onboarding solution and the Aha moment that makes value land.

## Aha moment

A new user connects their business bank account and views their first cash-flow snapshot (current cash, where money went, and what's due in the next 30 days) within their first session. It answers the owner's first question: "Do I have enough cash to cover what's coming?" Measured as the share of new trial users who connect a bank and view their cash-flow snapshot within 24 hours.

_____

## Onboarding prototype

1. **Welcome:** promise "See your cash flow in 2 minutes." Action: connect your business bank (secondary: explore with sample data).
2. **Connect bank:** search, sign in, pick the business account, with a read-only security note. Action: authorize the account.
3. **Importing:** progress bar as transactions load. Action (optional): enter the next payroll or big bill date.
4. **Cash-flow snapshot (Aha):** current cash, last 30 days in and out, 30-day outlook, and a headline like "You'll have $18,400 after payroll on Dec 15." Action: get this every Monday.
5. **Invite accountant (after the Aha):** invite your bookkeeper to review your books.

Prototype: https://claude.ai/artifact/59XSdoCdPJcpqoMjDFKcoc

![Cash-flow snapshot screen](finwise-onboarding-aha.png)

_____

## Why this activates

What the flow changes: Today, trial users land in a full product and most never bring in their own data. Only 30.51–45.42% of trial users ever import data. The new flow makes connecting a business bank account the first and only required step, and it ends on a cash-flow snapshot built from the user's real numbers: current cash, where money went in the last 30 days, and what's due in the next 30. The headline answers the owner's first question directly: "You'll have $18,400 after payroll on Dec 15."

Friction removed: Everything that isn't needed to reach the Aha moment comes after it: modeling, invoicing, extra accounts, settings, billing, team invites and product tours. Connecting a bank is one screen with a read-only security promise. While transactions import, the user sees progress and answers one optional question instead of waiting on a blank screen. If a user stalls, they can explore sample data with a constant prompt to connect their own bank.

Why more trial users stay: My Module 1 data showed that feature use alone doesn't convert. Modeling adoption rose from 10.78% to 58.26% while trial-to-paid stayed flat between 1.87% and 2.08%. What's missing is value on the user's own data. When owners see their real cash position early, they understand what they'd lose when the reverse trial ends, which is the loss aversion the model depends on. "Get this every Monday" turns the Aha moment into a weekly habit, and inviting an accountant afterward starts the Collaboration loop.

Link to my growth bet: This flow is the treatment in my Module 1 experiment. Success means trial-to-paid rises from 2% to 3%, with activation measured as the share of new trial users who connect a bank and view their cash-flow snapshot within 24 hours. 90-day retention is the guardrail.

_____
