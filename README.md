# Make.com Free Trial: Does It Exist, How Far Do 1,000 Credits Go, and What Do You Pay After the Free Month? (All Five Plans Compared)

Make.com has no trial of its paid plans that you can start with a click. Its pricing page offers a permanent Free plan instead: $0, 1,000 credits a month, two active scenarios, and the fastest schedule set at 15 minutes. The other free option is the one most "free trial" pages are actually describing. Sign up through a partner link and your first month runs on a paid plan with 10,000 credits, and no card is required.

Both options are free, and neither turns into a charge on its own. What separates them is how much you can build before you hit a wall, and what that wall costs to climb.

> **Quick pick:** if you want to run one or two small automations indefinitely, stay on Free. If you are testing whether Make can carry real business volume, take the 10,000-credit first month and count your credits while it lasts. Paid plans start at **$16/month for Core, or $12/month billed annually**.
> 👉 [Start with the 10,000-credit first month, no card needed](https://www.make.com/en/register?pc=mation)

## All five Make plans, and what Free leaves out

Every plan gets the same 3,500+ app integrations, routers, filters, and unlimited users. What changes is volume, speed, and the operational features around a scenario.

| Plan | Monthly | Annual (per month) | Credits/month | What changes | Start |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 | 2 active scenarios, 15-minute floor, no Make API | [Open a free account](https://www.make.com/en/register?pc=mation) |
| Core | $16 | $12 | 10,000 (up to 300,000) | Unlimited scenarios, 1-minute schedules, Make API | [See Core pricing](https://www.make.com/en/pricing?pc=mation) |
| Pro | $28 | $21 | 10,000 (up to 8,000,000) | Priority execution, custom variables, log search | [See Pro pricing](https://www.make.com/en/pricing?pc=mation) |
| Teams | $51 | $38 | 10,000 (up to 8,000,000) | Team roles, shared scenario templates | [See Teams pricing](https://www.make.com/en/pricing?pc=mation) |
| Enterprise | Custom | Custom | Custom | SSO, audit logs, overage protection, 24/7 support | [See Enterprise pricing](https://www.make.com/en/pricing?pc=mation) |

Annual billing takes 25% off every paid tier. Enterprise is the only route above 8,000,000 credits a month.

A few limits that decide whether a plan works for you, and that rarely make it into the sales copy:

| Plan | Fastest schedule | Max file size | Log retention | API calls per minute |
| --- | --- | --- | --- | --- |
| Free | 15 minutes | 5 MB | 7 days | None |
| Core | 1 minute | 100 MB | 30 days | 60 |
| Pro | 1 minute | 250 MB | 60 days | 120 |
| Teams | 1 minute | 500 MB | 60 days | 240 |
| Enterprise | 1 minute | 1,000 MB | 60 days | 1,000 |

A single execution is capped at 5 minutes on Free and 40 minutes on Core. Data transfer runs at 512 MB on Free, then 5 GB for every 10,000 credits on paid plans.

## What 1,000 credits actually covers

One module action costs one credit. A trigger costs one credit per run even when it finds nothing new, and routers, filters, and error handlers cost nothing. Make Code burns 2 credits per second of execution, and AI modules are billed on token usage, which makes them far more expensive per step than a normal action.

Here is what that means in practice:

| Scenario | Math | Credits/month | Fits Free? |
| --- | --- | --- | --- |
| Web form to CRM, 4 modules, 200 submissions | 200 × 4 | 800 | Yes |
| Daily report, 20 modules | 20 × 30 | 600 | Yes |
| The form flow, but polling every 15 minutes instead of a webhook | 2,880 runs + 200 × 3 | 3,480 | No |
| One module checking every 15 minutes | ~2,880 runs | 2,880 | No |
| Trigger returns 100 rows, 2 actions per row, once a day | 1 + 200 per run | 6,030 | No |
| 5 modules running hourly | 5 × 24 × 30 | 3,600 | No |

Two numbers carry most of the weight. **Polling every 15 minutes is about 2,880 runs a month, roughly three times the free allowance**, before a single action fires. And a trigger that returns 100 rows with two actions per row costs 201 credits in one run, so a once-a-day scenario quietly eats 6,030 a month. Bundles, not big workflows, are what break budgets.

The fix for the polling case is a webhook trigger, which fires instantly on every plan including Free and is not subject to the 15-minute floor. The same form-to-CRM flow drops from 3,480 credits to 800.

A 5-module scenario running hourly uses 3,600 credits a month, so the 10,000-credit entry tier holds two or three automations of that size. A scenario that checks every minute needs the 80,000-credit tier, which is a different conversation about budget entirely.

👉 [Check the current Core price and credit tiers](https://www.make.com/en/pricing?pc=mation)

## How the 10,000-credit first month works

The offer comes from Make's affiliate program, not from the pricing page. Make lets partners attach a promotion to their links so new accounts start on a paid plan free for one month with 10,000 credits, unlimited active scenarios, and 1-minute scheduling.

Which paid plan you land on depends on the promotion the link has switched on. Make's affiliate terms describe a month of Pro at 10,000 operations; some partner pages show Core. Treat the credit figure as fixed and the feature ceiling as whatever that tier carries.

Three things worth knowing before you sign up:

- No credit card is needed, so there is nothing for Make to charge automatically.
- When the month ends, the account drops back to the Free plan: 1,000 credits, 2 active scenarios. If you built five scenarios, pick which two keep running before the reset.
- The promotion applies at registration through the link. Signing up directly on make.com and asking for it later does not work.

👉 [Open Make through this link to apply the first-month promo](https://www.make.com/en/register?pc=mation)

## Where the free plan actually stops you

Credits are usually not the first limit people hit. **Two active scenarios is.** For most people that means one production workflow and one experiment, and the ceiling arrives within the first week.

The 15-minute floor only affects scheduled scenarios. Webhook-triggered scenarios run the moment data arrives, on every plan, so a form handler or an order notification fires in seconds even on Free.

The rest of the Free plan's hard edges:

- **No Make API.** You cannot manage scenarios programmatically or connect Make to your own tooling.
- **No custom variables.** Data cannot be shared across scenarios, which matters as soon as you build something second.
- **No Make Code App**, and no connections to your own AI provider. AI features exist on Free but are limited.
- **1 MB of data store.** Make allocates 1 MB per 1,000 credits with a 1 MB minimum per store, so Free gets exactly one small store. Core at 10,000 credits gets 10 MB to split.
- **A small webhook queue.** Each queue holds up to 667 items per 10,000 monthly credits. On Free, a burst of submissions while a scenario is paused can be rejected rather than queued.
- **No priority execution**, so runs compete with everyone else's.
- **Out of credits means stopped.** Scenarios halt until credits are added, with warnings at 75% and 90%. On Free, that pause lasts until the monthly reset.

What you can learn on Free is not trivial: mapping, filters, routers, iterators, aggregators, and error handling all work, and Make Academy is free. The one thing Free cannot tell you is what your own workload costs in credits.

👉 [Compare Free and Core on the pricing page](https://www.make.com/en/pricing?pc=mation)

## What you pay, and how to pay less

Monthly to annual is a straight 25% difference: Core $16 to $12, Pro $28 to $21, Teams $51 to $38.

Annual billing changes the credit rules by tier, which is easy to miss. On Core, annual credits still reset every month. On Pro and Teams, annual credits can be spread across 12 months. If your usage is seasonal, that difference alone can justify the Pro tier.

Running past your allowance has a price too. You can buy extra credits manually in units of 1,000, or turn on automatic purchases in units of 10,000, capped at the credit count of your subscription. Every overage credit costs the plan's per-credit price plus 25%, so topping up is always more expensive than moving up a tier that fits.

Two official discounts exist that most buyers never ask about. Organizations under 20 employees can apply for Make's Start-up Plan, which takes 50% off. Make also emails unique coupons that can grant a short plan trial, a discount, or extra credits, redeemed under Organization, then Subscription. Neither is a public code you will find on a coupon site.

One caution: Make has restructured its paid tiers more than once recently, so confirm the numbers on the pricing page before you pay rather than trusting a screenshot.

## Who should not pay for Make

Two groups are better off not upgrading.

If you only need simple two-step automations, Zapier gets you to a working setup faster. It charges per task, a successful action, and runs about $20 a month for 750 tasks. Make's credit model is cheaper per unit of work and considerably more capable once a scenario gets complex, but the learning curve is real, and a two-step zap does not reward it. n8n, which bills per workflow execution, is the other option worth pricing if you expect very high run counts.

If you have one or two quiet scenarios triggered by webhooks, Free is genuinely enough. The 15-minute floor does not apply to webhooks, and 1,000 credits goes a long way when each run is a handful of modules. Upgrade when the second scenario cap or a scheduled check every few minutes forces the issue, not before.

Also skip the upgrade if the only reason is that you have run out of credits during a burst. A stalled scenario is often a polling design problem wearing a billing costume.

## Which one to pick

- One or two light workflows, webhook-driven → **Free**, indefinitely.
- Three or more scenarios, or anything needing a schedule faster than 15 minutes → **Core**, $16 monthly or $12 annual.
- Priority execution, custom variables, full-text log search, or credits you want to spend unevenly across a year → **Pro**, $28 or $21.
- Several people building and sharing scenarios → **Teams**, $51 or $38.

Before you commit to an annual plan, do two things: write down the date the free month ends so the drop back to 1,000 credits does not catch a live automation mid-run, and estimate your monthly credits from actual runs rather than module count. The tier you buy should be set by the credit level you measured, not the entry price on the card.

👉 [Start on Free, or take the 10,000-credit first month first](https://www.make.com/en/register?pc=mation)
