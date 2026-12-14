# Make.com Enterprise Pricing: What It Actually Costs, What's Included, and When Teams at $38 a Month Is Enough

Make doesn't publish a price for its Enterprise plan. Every other tier shows a number on the pricing page; Enterprise just says "Contact sales," and the quote depends on your credit volume, contract length, and whatever your security and procurement teams negotiate. That's the short answer to make.com enterprise pricing.

For an anchor, the public plans were verified at 10,000 credits/month in December 2026: Core at $16/month ($12 billed annually), Pro at $28 ($21), Teams at $51 ($38), and Free at $0. Most companies evaluating this keyword will land on Teams, not Enterprise. The Enterprise budget mostly buys governance and guarantees: SSO enforcement, audit logs, overage protection, a 99.5% uptime SLA, and compliance paperwork.

> **Quick take:** Under roughly 50 people, no SSO mandate, no SOC 2 questionnaire breathing down your neck? Teams at $38/month billed annually is almost certainly enough. Enterprise is for security reviews, SAP/local-network access, and high-volume credit use where a usage spike shouldn't halt every scenario. 👉 [See all five plans and current prices on Make's pricing page](https://www.make.com/en/pricing?pc=mation)

## All five plans at a glance

Prices are the US list at the 10,000-credit slider point, checked December 11, 2026. Annual figures are per month, billed yearly ("Save 25%" per Make's page).

| Plan | Monthly billing | Annual (per month) | Credits included | What it adds over the tier below | Link |
| --- | --- | --- | --- | --- | --- |
| Free | $0 | $0 | 1,000 | Visual builder, 3,500+ apps, routers and filters; 2 active scenarios, runs at most every 15 minutes | [Start free](https://www.make.com/en/pricing?pc=mation) |
| Core | $16 | $12 | 10,000 (up to 300,000) | Unlimited active scenarios, runs down to the minute, Make API access, 100 MB files | [Get Core](https://www.make.com/en/pricing?pc=mation) |
| Pro | $28 | $21 | 10,000 (up to 8M) | Priority execution, custom variables, full-text log search, yearly credit pool on annual billing | [Get Pro](https://www.make.com/en/pricing?pc=mation) |
| Teams | $51 | $38 | 10,000 (up to 8M) | Teams and team roles, shared templates, Analytics Dashboard, 3 event subscriptions | [Get Teams](https://www.make.com/en/pricing?pc=mation) |
| Enterprise | Contact sales | Contact sales | Custom | SSO, audit logs, overage protection, custom functions, enterprise apps, 24/7 support, 1,000 API calls/min | [See Enterprise details](https://www.make.com/en/pricing?pc=mation) |

Two pricing details the table hides: buying Pro at 10,000 credits costs the same as Core at 20,000, so Pro is a features purchase, not a volume purchase. And Core stops at 300,000 credits; anything above that lives on Pro or a custom Enterprise deal.

## What Enterprise actually includes

Make's comparison grid lists these as Enterprise-only:

- **Governance:** company SSO via your own OAuth2 or SAML2 identity provider, forced 2FA, domain claim, audit logs of user actions, and an admin read-only view of scenario names, modules, and credit usage. Note that logging in *with* Google or GitHub exists on every plan; Enterprise SSO means enforcing *your* identity provider across the org.
- **Overage protection:** scenarios keep running after you hit the credit limit instead of stopping and queueing. On lower plans, running out stops execution.
- **Scale limits:** 1,000 Make API calls per minute (Teams caps at 240), 60-day execution logs (30 on Teams), 1,000 MB file uploads (500 on Teams), unlimited event subscriptions to your own HTTPS endpoints (3 on Teams).
- **Access and integrations:** the Value Engineering team for onboarding and architecture, custom functions support, an on-prem agent for reaching local networks and core apps like SAP, and enterprise app integrations such as Workday finance modules, Coupa, ServiceNow, Greenhouse, and Infor M3.
- **Support and uptime:** Make's own security page states Enterprise customers get a 99.5% Cloud Service Uptime SLA and defined support SLAs, and that the Enterprise platform runs in a separately managed AWS environment isolated from self-service customers. Third-party reviews add a 2-hour response commitment under 24/7 priority support; Make's pricing page doesn't publish a response-time number, so treat the 2-hour figure as vendor-claimed rather than confirmed.
- **Security posture:** ISO 27001 certification, SOC 2 Type II and SOC 3 audits, GDPR, AES-256 encryption at rest, TLS 1.2/1.3 in transit. These come from Make's security and compliance page, and they're the answers your security reviewer will ask for first.

👉 [Request an Enterprise quote from Make's sales team](https://www.make.com/talk-to-sales?pc=mation)

## Enterprise or Teams? A decision rule

Skip Enterprise if most of these describe you: fewer than 10–20 users, no SSO requirement, no compliance audit pressure, credit usage that's stable month to month. Teams already covers collaboration (roles, shared templates), the Analytics Dashboard, and priority-tier execution, and its annual price is $38 versus Core's $12. Pro makes sense when you need priority execution or full-text log search but don't have a team yet.

Buy Enterprise when any of these is a hard requirement:

- A customer or auditor needs SOC 2 answers, a DPA, or documented access controls tied to your IdP.
- You need to reach SAP or other on-premise systems through the on-prem agent.
- Credit usage swings hard. Overage protection alone can be worth it: without it, exhausted credits stop every scenario mid-month.
- You depend on execution history beyond 30 days for troubleshooting or reporting.

## The real total cost behind any plan

Whether you quote Enterprise or pick off the shelf, the bill is driven by credits, and credits replaced operations on August 27, 2025. Most module actions cost 1 credit, routers and filters are free, and error handlers (Rollback, Break, Resume, Commit, Ignore) cost nothing. Make's own FAQ says a single scenario run can use "anywhere from two credits to thousands," and 10,000 credits covers roughly 2,000 runs of a 5-module scenario or 1,000 runs of a 10-module one.

Four cost mechanics that don't show up in plan comparisons:

1. **Extra credits carry a 25% surcharge.** Since November 6, 2025, both manual and automatic top-ups cost 25% above your plan's rate. On Core monthly at $1.60 per 1,000 credits, extras run about $2.00 per 1,000; on annual billing ($1.20 per 1,000), about $1.50. Auto-purchase fires in blocks of 10,000 and is capped at your subscription size per cycle.
2. **Empty polling still bills.** A trigger that checks every minute spends 1,440 credits a day even when nothing new turns up, roughly 43,200 credits a month before any action runs. That alone forces the 80,000-credit Core tier at $72/month. Wherever possible, use webhooks so the other app pushes data to Make.
3. **AI features bill differently depending on whose key runs the step.** Connect your own OpenAI or Anthropic key on any paid plan and the module costs 1 credit per operation, with tokens billed by the provider. Use Make's AI Provider and tokens burn credits too (GPT-5 mini converts at roughly 3,616 input or 452 output tokens per credit). For AI agents, price a range rather than an average: one Reddit user put it well, saying 60,000 credits "could mean very different things depending on the workflow."
4. **Maia and Make Code draw from the same pool.** Make's own screenshots show single Maia replies at 140.04 and 160.18 credits, and the Make Code app charges 2 credits per second of execution on paid plans.

If your realistic monthly consumption lands well above your plan tier, Enterprise's overage protection, or simply a bigger negotiated credit block, will usually beat paying the 25% surcharge every month.

## How the enterprise math compares

Pure information, no recommendations: Zapier bills per task, where each action in a run is a task. The same 1,000-orders-per-month workflow with four actions costs 4,000 tasks there, which needs its Professional 5,000 tier at $89/month billed annually, against Make Core's $12. n8n bills per workflow execution rather than per step, its Starter plan runs $24/month for 2,500 executions, and it can be self-hosted, which some enterprises prefer for data control. Zapier lists more integrations and is easier for non-technical teams to maintain; Make wins on per-run cost for multi-step scenarios, which is exactly the shape enterprise automation tends to have.

## FAQ

**How much does Make Enterprise cost?**
There's no public price. The official pricing page lists it as custom, and no verified source publishes a starting figure, so any "from $X" claim you see elsewhere is a guess.

**How do I get a quote?**
Through the Talk to Sales link on Make's site, or by contacting sales from the pricing page. Expect questions about credit volume, user count, hosting region (AWS EU or North America), and security requirements.

**Is there a discount program?**
Yes. The Start-up Program targets companies under 20 employees that have raised no more than $5 million: free Teams for up to 6 months, then 3 months at 50% off any plan. Automation agencies and recent paying customers are excluded.

**How much does annual billing save?**
25% on every public tier: Core drops from $16 to $12 per month, Pro from $28 to $21, Teams from $51 to $38.

**Do prices differ by country?**
They do. The US list shows Core annual at $144/year, Germany and the UK show $132, and some countries list around $9 per 10,000 credits. India and Australia get a single "Make Plan" instead of the Core/Pro/Teams split.

**Bottom line for the decision:** if SSO, audit logs, an uptime SLA, or on-prem access are on your requirements list, get an Enterprise quote and negotiate credits hard. If they aren't, Teams at $38/month billed annually is where most companies should stop. Before you click buy on any tier, run one real workflow for a month and check its actual credit burn; the slider you pick on day one matters less than whether your polling intervals and AI calls match it. 👉 [Compare every plan and current pricing on Make](https://www.make.com/en/pricing?pc=mation)
