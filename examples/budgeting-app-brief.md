# Design Brief: Budgeting & Savings App for Gig Workers

## At a glance
**Why we're building this.** Gig income arrives in unpredictable lumps, so the monthly-budget model — know your income, then allocate — simply breaks. Get it wrong and the cost isn't a missed savings goal; it's an unpayable tax bill, overdraft spirals, and chronic financial anxiety.

**Who it's for.** The full-time-or-near-it rideshare/delivery driver, deciding about money tired, one-handed, and between gigs — never a patient planner at a desk.

**The core insight.** Don't make them budget — split each deposit the moment it lands into tax / essentials / savings, so the right thing happens with no future-oriented decision required.

**Things to know before you design.**
- Lead with one hero number — "safe to spend right now."
- Auto-fund and visibly wall off the tax bucket so it never reads as spendable.
- Budget essentials from the lean-month baseline; one-handed, high-contrast, interruptible.
- v1 is standalone (manual + bank-linked income); platform integrations come later.
- Central tension: automation is the strongest lever, but users who feel out of control may distrust an app that moves their money.

## The user
On a phone, between gigs — parked, waiting for the next ping, often at night, with glare and noise, in sessions of seconds. Tired and under financial scarcity, which itself taxes attention and self-control before they even open the app. Under that load they tunnel onto the urgent bill and neglect everything outside it (taxes, next month). So design for **recognition over recall** and single-glance status, never planning. Constraints: one-handed, interruptible, high-contrast, near-zero math.

## Problem & goals
Replace the broken monthly budget with cash-on-hand, pay-as-you-earn allocation. You'll know it worked when: taxes are always set aside (no year-end cliff), essentials stay covered through a slow week, a real buffer grows, and money anxiety drops at the moment of use.

## Design direction
- **Tone & intent** — calm, plain-spoken, steadying; a co-pilot, not a scolding spreadsheet. It should feel like relief and control in a stressful moment.
- **Must** — one hero "safe to spend" number; auto-split each deposit (user confirms, never calculates); tax bucket segregated; one-handed + AA contrast + survives interruption; show a *range*, never a false single income forecast.
- **Anti-patterns** — no fixed-monthly-budget assumption; no required math or setup before value; no guilt on low-income weeks; no burying the tax set-aside; no dense dashboards; no nagging notifications while driving.

## Scope
**v1:** mobile app; manual + bank-linked income; automatic per-deposit split with a default tax rate; "safe to spend" home; lean-month essentials baseline; buffer/savings progress.
**Later:** platform/payroll integrations (Uber/DoorDash); quarterly-tax filing; freelancer invoicing; investing; advanced custom split rules.

---
*Grounding (optional appendix): scarcity taxes working memory (Mullainathan & Shafir); present bias makes manual saving lose to now, so automation acts as a commitment device; informal workaround = separate tax/spend accounts, made automatic. Full sources available on request.*
