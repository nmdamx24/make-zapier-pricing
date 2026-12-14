# Make vs Zapier Pricing: What Each Plan Really Costs, Why 750 Tasks Isn't the Same as 10,000 Credits, and Which Bill Comes Out Lower (Full Plan Tables + Real Workload Math)

Make Core starts at **$12/month billed yearly** for 10,000 credits. Zapier Professional starts at **$19.99/month billed yearly** for 750 tasks. Those two numbers get compared all the time, and they're nearly meaningless side by side, because the two platforms bill for different things. Zapier counts each successful action; Make counts every module that runs, triggers included. For most multi-step workloads, Make bills noticeably less for the same work. Below: full plan tables for both (plus n8n), how the billing units convert, the costs Make doesn't put on the pricing page, and rules for picking the cheaper bill for your specific automations.

> **Quick pick:** If your workflows have three or more steps, run more than a few hundred times a month, or need more than one user, Make's Core plan at $12/month (annual) usually covers work that pushes Zapier into a much higher task tier. 👉 [Check Make's current plans and pricing](https://www.make.com/en/pricing?pc=mation)

## Make: every plan on the pricing page

Prices below are the US list prices as of late 2026, shown at the base 10,000-credit tier. Every Make plan includes unlimited users, even the free one.

| Plan | Monthly billing | Annual (per month) | Credits & key differences | Sign up |
| --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 credits/mo, 2 active scenarios, 15-min minimum interval, routers and filters included | [Create a free account](https://www.make.com/en/register?pc=mation) |
| Core | $16/mo | $12/mo | 10,000 credits/mo, unlimited active scenarios, per-minute scheduling, Make API access | [Start on Core at $12/mo billed yearly](https://www.make.com/en/pricing?pc=mation) |
| Pro | $28/mo | $21/mo | 10,000 credits/mo, priority execution, custom variables | [See Pro's yearly rate](https://www.make.com/en/pricing?pc=mation) |
| Teams | $51/mo | $38/mo | 10,000 credits/mo, teams and roles, shared templates | [See Teams' yearly rate](https://www.make.com/en/pricing?pc=mation) |
| Enterprise | Contact sales | Contact sales | Custom functions, SSO, 99.5% uptime SLA, audit logs | [Get in touch via the pricing page](https://www.make.com/en/pricing?pc=mation) |

Two things the table hides. First, higher credit tiers scale up on the same plan: Core with 20,000 credits runs $21/month annual ($28 monthly), so you rarely need to jump a whole plan tier to add capacity. Second, Make shows different price lists by country. The figures above are the US ones; outside the US the same Core plan has been listed closer to $9–10/month billed annually. Check the page from your own location before budgeting.

## Zapier: every plan on the pricing page

Zapier's prices rise with the task tier you choose. These are the smallest tiers, and Zapier's Free and Professional plans are limited to one user.

| Plan | Monthly billing | Annual (per month) | Tasks & key differences |
| --- | --- | --- | --- |
| Free | $0 | $0 | 100 tasks/mo, two-step Zaps only, 1 user |
| Professional | $29.99/mo | $19.99/mo | 750 tasks/mo, 1 user |
| Team | $103.50/mo | $69/mo | 2,000 tasks/mo, up to 25 users |
| Enterprise | Contact sales | Contact sales | Custom |

For scale: at the 10,000-task tier, Professional costs $129/month billed yearly ($193.50 monthly) and Team $169 ($253.50 monthly). Zapier offers a 14-day Professional trial with no credit card, which Make doesn't; Make's no-cost entry is its permanent free plan instead.

For reference, n8n Cloud (the third option people compare) bills per execution: one full run of a workflow counts once no matter how many steps. Cloud Starter is $24/month ($20 annual) for 2,500 executions, there's no free cloud plan, and the 14-day trial caps at 1,000 executions.

## Why 750 tasks vs 10,000 credits can't be compared directly

This is the whole pricing story in one section. Zapier charges a task only when an action completes successfully. Triggers never cost a task, checking for new data never costs a task, and failed actions don't count. Make charges a credit for every module that runs, including the trigger module and every polling check.

The practical conversion: a workflow with one trigger and one action is about **1 task on Zapier and 2 credits on Make**. Zapier's unit is roughly half of Make's, but Zapier's allowance is also roughly a thirteenth of Make's at the entry tier. Three worked examples:

**Example 1: 10,000 runs/month of a trigger + one action.** Make needs about 20,000 credits, which is Core at $21/month billed yearly ($252 a year, or $28 month to month at that tier). Zapier needs the 10,000-task Professional tier at $129/month billed yearly ($1,548 a year, $193.50 monthly). Same workload: $252 vs $1,548 on annual billing.

**Example 2: about 8,000 action steps/month.** Zapier needs the 10,000-task tier: $129 annual, $193.50 monthly. Make counts the trigger too, so call it 8,000 credits: the 10,000-credit Core tier, $12 annual, $16 monthly. A bootstrapper blog that ran this exact math put it plainly: the same work cost one writer's friend roughly ten times more on Zapier, entirely because of how the tasks added up. That's one person's bill, not a law, but the arithmetic behind it checks out.

**Example 3: a form intake at 500 submissions/month, trigger + three actions.** Zapier bills 1,500 tasks, which overflows the 750-task plan and forces a higher tier. Make bills about 2,000 credits. If the form app only offers a polling "Watch" trigger, add roughly 2,900 checks a month at the 15-minute interval, and it still fits inside Core's 10,000 credits.

The pattern holds across every tier the third-party comparisons checked: for the same workload, Make's monthly bill comes out lower. Zapier's task efficiency catches up somewhat past roughly 100,000 actions a month, but never flips the result at published prices.

## The costs Make's pricing page doesn't headline

Make's cheap bills come with fine print worth knowing before you commit:

- **Empty polling burns credits.** A trigger that checks every minute and finds nothing spends 1,440 credits a day, all month if nothing changes. Your scheduling settings affect the bill as much as your actual workload does. Prefer instant webhook triggers where the app offers them; those only run when data arrives.
- **Actions bill per bundle.** If a trigger returns 10 items and each passes through one delete action, that's 11 credits. A module looping over 5 attachments is 6 credits. Complex scenarios can use more credits than the module count suggests.
- **Overage costs about 25% more.** Extra credit packs and auto-purchased bundles run roughly 1.25 times your plan's per-credit rate (Make introduced this surcharge in November 2025). Packs come in 1,000 and 10,000 sizes, and Core, Pro, and Teams can auto-buy 10,000 when you run dry.
- **The free plan can't buy extras.** Burn through the 1,000 free credits and your scenarios simply stop until the next cycle. On paid plans, scenarios also stop when credits run out, unless you've turned on auto-purchase. Unused credits expire at the end of each billing period; nothing rolls over.

Zapier behaves in the opposite direction when you exceed your tier: by default, Zaps keep running on pay-per-task billing at about 1.25 times your plan's per-task rate, and only pause at three times your plan's task limit. If you'd rather hard-stop, you have to turn that off manually.

## Where Zapier's pricing genuinely wins

Credit where it's due, because Zapier's model is cheaper in specific situations:

- **Triggers and checks are free.** A workflow that waits all day for something to happen costs nothing on Zapier until it acts. On Make, every polling check costs a credit whether or not it finds anything.
- **Built-in tools cost zero tasks.** Filter, Formatter, Paths, Delay, Looping, Digest, Storage, Tables, and Forms are all free steps on Zapier. If your automations lean heavily on these, Zapier's effective price per useful action improves. (Make's routers and error handlers are also free, but its equivalent logic modules do consume credits.)
- **Two-step Zaps are its sweet spot.** On the free plan (100 tasks) or Professional, a simple trigger-plus-action automation is exactly what Zapier prices for, and it bills half the units Make does for it.
- **Bigger app catalog.** Zapier claims 8,000+ integrations against Make's 3,500+, by each vendor's own count. If your stack leans on niche SaaS tools, check both catalogs first. The counterpoint: Make generally lists about twice as many preset actions per app, and its HTTP module connects to anything with an API.

On features beyond billing, the gap is real but different in kind. Make puts no cap on modules per scenario or routes per scenario; Zapier caps Zaps at 100 steps and 10 branches. Make includes AI Agents and its Grid visualization in every paid plan, while Zapier sells Agents and Chatbots as separate add-ons (Make's own comparison claims a fully equipped Zapier AI setup can cost over six times its Core plan; that's the vendor talking, but the separate-billing part is factual). Both platforms hold SOC 2 Type II, ISO 27001, and GDPR compliance.

## How to pick: rules by scenario

- **Two-step automations, low volume, or heavy use of formatters/filters/delays** → Zapier is likely cheaper and simpler. Its free plan and 14-day Professional trial cost you nothing to verify.
- **Three or more steps, a few hundred runs a month or more, more than one user, branching logic, or iterators** → Make. Core at $12/month annual covers workloads that push Zapier past $100/month, and everyone on your team can use the account.
- **Long workflows with few executions each month** → n8n's per-execution model is worth a look, since a 20-step workflow still counts as one run. Its entry plan costs more than Make's, but the counting is far kinder to long scenarios.
- **Just learning automation** → both free plans are genuinely usable and neither is time-limited. Make's allows multi-step scenarios but only 2 active ones at a 15-minute minimum interval; Zapier's allows 100 tasks but only two-step Zaps.

## FAQ

**What will I actually pay in the first year?** On annual billing, Make Core is $144/year for 10,000 credits/month; Zapier Professional is about $240/year for 750 tasks/month. Monthly billing raises both by about 25%: Make Core $192/year, Zapier Professional $360/year. Neither platform advertises refund policies, so the risk-free entry is Make's free plan or Zapier's 14-day trial.

**Is 10,000 credits a month enough?** For one or two multi-step scenarios running a few hundred times a month, comfortably. Count your modules per run, multiply by expected runs, then add your polling checks. If a scenario has a trigger plus four actions running 1,000 times a month, that's about 5,000 credits, inside Core. The same workload is 4,000 Zapier tasks, which needs the $89/year billed Professional tier and up.

**Does the price change by country?** Yes, on Make's side. The US list shows Core at $12/month annual; other regions have shown closer to $9. Zapier's published prices don't vary the same way. Always check from your own location.

**How hard is migrating from Zapier to Make?** There's no automated import. You rebuild each Zap as a scenario manually, with a terminology map: Zaps become scenarios, steps become modules, paths become routes. Make publishes 7,900+ prebuilt templates, so common workflow shapes usually have a starting point. Budget an afternoon for a handful of automations, not an hour.

## Before you commit to either bill

The only reliable way to know which platform is cheaper for you is to count units on your own workflows. Take your busiest recurring automation, note how many modules it has and how often it runs, and apply the conversion from this article: Zapier bills successful actions only, Make bills every module plus every polling check. One caveat worth repeating: on Make, watch your trigger schedules, because a one-minute polling trigger with no results can quietly eat 1,440 credits a day.

If the math points where it does for most multi-step workloads, start free, watch one real week of usage, then upgrade. 👉 [Create your free Make account and start counting](https://www.make.com/en/register?pc=mation)
