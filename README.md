# treg vs zapier mcp: which does your agent need, what does a call cost, and when is running both the cheaper answer? (billing tables and per-call math)

Treg and Zapier MCP both attach to an agent through a remote MCP server, and that is roughly where the overlap ends. Treg sells paid data from vendors you have no account with, metered per call at the provider's own rate out of a prepaid balance with a stated 0% markup. Zapier MCP executes actions inside the 9,000+ apps you already connected to Zapier, at 2 tasks per successful tool call.

The two bill in different units, which is why comparing them takes more work than either pricing page suggests. Treg quotes dollars per call before it runs. Zapier quotes tasks, and a task's dollar value depends on the plan you're on.

## Short answer: one supplies data, one takes actions

Treg describes itself as an OpenRouter for tools: one API key, one balance, many paid APIs. The catalog covers keyword and SERP data, backlinks, people and company enrichment, social profiles and posts, ad libraries, web search and scraping, plus image, video and voice generation. Sizing, per Treg's own comparison pages from November 2026, runs at roughly **4,200 to 4,300 tools across 136 to 141 providers**. That range is the honest figure; those pages have been revised several times and the catalog is still growing.

Zapier MCP is the opposite shape. Your agent gets the apps already connected to your Zapier account and can send email, update a CRM, post to Slack, change ad settings. Zaps and triggers keep running on their own schedule, which Treg explicitly does not offer.

Both connect the same way in principle. Treg runs a remote MCP server with OAuth or a token header and works with Claude, ChatGPT, Claude Code, Codex and Cursor, alongside an HTTP API, a CLI and an agent skill (no SDKs). Zapier MCP is Streamable HTTP, included on every plan, with a TypeScript SDK and CLI attached.

The decision rule in one line: **if the agent needs information from a vendor you don't have an account with, that's Treg; if it needs to do something inside an app you've already connected, that's Zapier MCP.**

> **Run Treg** when the job is lookups: keyword volume, backlinks, work emails, ad libraries, scraped pages, and you want each call priced in dollars before it fires.
> **Run Zapier MCP** when the job is a write: send the email, move the deal stage, post the update. Every successful call costs 2 tasks from the pool your Zaps already use.
> **Run both** when the agent has to find something and then act on it. The two bill separately and neither covers the other's job.

👉 [Open a Treg balance and price one call before you commit](https://go.treg.to/frvps)

## How Treg charges: a prepaid balance, not a plan ladder

There is no tier to pick. Treg's pricing page documents a billing model rather than a plan ladder: you top up a team balance, and every tool shows its rate, the source of that rate and the date it was checked, before the call runs. No subscription, no seats, no top-up fee, and the 0% markup is written into the terms rather than announced on a marketing page.

| What you're paying for | What it covers | Price and billing | Start |
| --- | --- | --- | --- |
| Catalog calls on Treg's keys | SEO and SERP, backlinks, people and company enrichment, social posts, ad libraries, scraping, media generation (about 4,200–4,300 tools across 136–141 providers) | The provider's own rate per call, **0% markup**, deducted from a prepaid team balance. No subscription, no seats | [Open a balance](https://go.treg.to/frvps) |
| New account credit | One-time trial for a verified account | **$1.00**, once, no card required | [Claim the $1.00 credit](https://go.treg.to/frvps) |
| Your own provider keys | Any vendor where you already have an account | **$0**, never metered; your key always wins over the shared one | [Add your own key](https://go.treg.to/frvps) |
| Your own tools and CLIs | APIs, CLIs and skills your team registers behind the same token | **$0**, never metered | [Register your team's tools](https://go.treg.to/frvps) |
| Connected accounts | Google Ads, Meta Ads, Analytics, Search Console, LinkedIn, Slack, X and others | **$0**, never metered, except X through Treg's own X app, which X bills per use | [Connect an account](https://go.treg.to/frvps) |
| Self-hosting | The same code, on your own infrastructure | Apache 2.0 with added terms; running it for your own team is allowed, hosting it for third parties needs permission | [Self-host for your team](https://go.treg.to/frvps) |

One practical detail the public pages leave open: Treg doesn't publish a minimum top-up. Its open-source code defaults to a $10 minimum and a $2,000 maximum per top-up, suggests $10, $50, $100 and $200 amounts, and adds 5% to 15% bonus credit on top-ups of $50 or more, paid as promotional credit that isn't refundable. The hosted service's own settings aren't published, so confirm the number on the billing page before you fund an account.

👉 [Check the current top-up amounts and start with the free $1.00](https://go.treg.to/frvps)

## How Zapier MCP charges: tasks, two per successful call

Zapier bills everything in tasks, and MCP draws from the same pool as your Zaps. That single fact drives most of the surprises in this comparison.

| Plan or rule | What's published |
| --- | --- |
| Free | 100 tasks a month, about **50 MCP tool calls**, shared with your Zaps |
| Pro | From **$19.99/month** |
| Team | From **$69/month** on annual billing |
| Per call | **2 tasks** per successful MCP tool call |
| Failed calls | 0 tasks |
| Overrun | Pay-per-task at **1.25x to 2.5x** the base rate, capped at 3x the plan's limit, then it pauses. Turn the feature off and usage stops at your limit instead |
| SDK calls | **1 task** per call from December 1, 2026 |
| Where it runs | Streamable HTTP on every plan, no separate contract; MCP sits inside your existing task allowance |
| Governance | SOC 2 Type II, SAML SSO, SCIM, app access controls and action restrictions that also constrain what agents can do through MCP; audit logs 6 months on Team, 1 year on Enterprise |

Zapier publishes the starting prices above but the task allowance attached to each paid tier isn't in the figures I checked, so read it off your own plan page before doing the arithmetic. Treg's table lists Zapier's own numbers as "not published" for a reason: the dollar cost of a call depends entirely on what a task costs you.

## What two tasks actually buys you

On the Free plan, 100 tasks at 2 tasks per successful MCP call is **50 calls a month**. That's the whole budget, and it's the same 100 tasks your Zaps spend. An agent that retries a call it thinks failed, or loops on a successful one because nothing in the response tells it to stop, eats the allowance your automations rely on.

The December 1, 2026 change to SDK billing is the cheaper route where your architecture allows it. At 1 task per call, the same 100 tasks cover 100 calls rather than 50, and the same doubling applies to any larger allowance. If your agent can call Zapier's SDK instead of the MCP tool for the same action, you cut the per-call cost in half.

Paid plans behave differently. With pay-per-task on, overruns continue at 1.25x to 2.5x the base rate up to 3x the plan's limit and then pause. That ceiling protects the bill, but it also means a long agent run can stop mid-task rather than finish.

## What one Treg call actually costs

Every Treg tool shows its rate before the call, with the source and the date it was verified, and the charge lands in a balance ledger you can audit afterwards. That transparency is worth less than it sounds until you look at the spread between cheap and expensive calls.

Take the DataForSEO resale as an example, since Treg routes to it. Google organic SERP results run **$0.0006 per SERP** on the standard queue, $0.0012 on priority and $0.002 live. Same provider, same underlying data, more than 3x between the cheapest and the most immediate option. Your $1.00 of starting credit covers roughly 1,660 standard SERP lookups, or 500 live ones.

Enrichment is a different order of magnitude. Treg's own pricing page walks through a people-and-company run: 50 companies in, 27 kept by a gate before any paid step, 20 verified deliverable leads out, **$2.33 metered in total, about $0.12 per deliverable lead**. The same filter without the gate cost $3.62 to produce 27 leads. The page also shows how miss handling varies by vendor: Hunter, Kitt and LeadMagic settled every miss at $0.00, while Findymail billed all 27 calls at list rate, 7 misses included.

Three billing rules follow from that, all verifiable on Treg's pages and operating docs. Tools priced per success cost nothing when they miss, tools priced per call charge whether or not the answer was useful, and routed tools bill the provider that answered plus any earlier provider that bills for a miss, with a per-call ceiling of $1 by default capping the whole attempt. Retries sent with the same idempotency key return the stored answer for free, and a repeat of a question your team already asked is billed at a tenth of the price unless you opt out of the archive.

👉 [See per-call prices on the live catalog before you run a batch](https://go.treg.to/frvps)

## The limits that show up after you've picked

### On Treg

**No uptime or support commitment.** Treg's terms describe the hosted service as having neither. That's a fair trade for a side project and a real risk for anything tied to revenue, so check whether the early-access wording still applies before you build a pipeline on it.

**Two big names need your own key.** Semrush and Crunchbase run only on your own key, and Ahrefs isn't in the catalog at all. If your agent's main job is Ahrefs lookups, Treg isn't the layer you want.

**X is the one metered exception.** Calls through Treg's own X app are billed by X per use, so "connected accounts are never metered" has a footnote.

**Spend caps stop at the call.** There's a team daily cap, a per-call ceiling, per-member daily call caps and daily budgets per tagged customer (advisory). There is no per-key hourly or lifetime cap. The `X-Treg-Route-Max-Cost` header caps a single call and nothing else, so a loop that keeps firing cheap calls will keep spending until your daily cap trips. Build your own guardrail for long agent runs.

**Requests pass through a proxy.** That's how any gateway works, and I couldn't find a public statement on data retention. If your enrichment calls carry customer data, ask before you route them.

**You get the provider's raw answer.** Routed tools add a thin wrapper and say so. Your agent still has to pick the provider, chain fallbacks and merge results into something usable.

**No triggers, no scheduled workflows.** Writes in connected accounts are supported, and your team can register its own APIs and CLIs. But nothing runs on a schedule. The agent runs the steps.

### On Zapier MCP

Free gives you about 50 calls a month, shared with your Zaps. Overruns run to 3x your plan's limit before pausing. Audit logs last 6 months on Team and a year on Enterprise. On the other side of the ledger, the governance stack is real and mature: SOC 2 Type II, SAML SSO, SCIM, and app access controls and action restrictions that apply to agents as well as people. Treg's equivalent is encrypted secrets plus team roles (owner, admin, member, viewer) with tool access set per member.

What Zapier's public pages don't describe is paid data with no vendor account. Every comparison row for that is marked not published, which means the pages checked don't say, not that the capability is absent.

👉 [Set a per-call ceiling on Treg before your first agent loop](https://go.treg.to/frvps)

## When Treg is the wrong purchase

If the agent's job is sending email, updating a CRM or posting in Slack, buy the action layer. Treg can write into connected accounts, but it isn't built for that and you'd be paying per call for something Zapier already includes in your task pool.

If your volume is mostly SEO data, buy it direct. DataForSEO sells the same Google SERP data with a $1 trial credit and a $50 minimum top-up, and exposes 8 APIs over MCP at `mcp.dataforseo.com/v3/mcp`. Once you're past $50 a month, the middle layer stops earning its place.

| Tool | What it's for | Verified pricing |
| --- | --- | --- |
| DataForSEO | SEO data bought direct, 8 API families over MCP | $1 trial credit, $50 minimum top-up; Google organic SERP $0.0006 standard, $0.0012 priority, $0.002 live |
| Apify | Scraping, social and maps data through an Actor marketplace | $5/month free usage, from $19/month; SOC 2 and GDPR stated |
| Composio | Actions across 1,500+ apps | 100,000 free calls/month, Pro $29/month, $0.0003 per call beyond the free allowance; pricing for accounts created after August 15, 2026 may differ |
| Arcade | Per-user auth and governance for agent actions | 2,000 free calls/month, $25/month plus $0.01/call and $0.10 per auth event; SOC 2 |
| Pipedream Connect | Agents your own product's users connect their accounts to | $99/month at the annual rate plus $2/user over 100; free in dev mode only |
| Zapier MCP | Actions in apps already connected to Zapier | 2 tasks per successful call, Free 100 tasks, Pro from $19.99/month |

Apify is the closest like-for-like swap if scraping and social data are most of what you use Treg for. Its MCP page claims 77K+ tools, and the popular Actors carry serious usage, though you're buying scrapers rather than a uniform per-call price sheet.

## Picking by the job in front of you

**The agent researches prospects, then writes to them.** Treg for the enrichment and company data, Zapier MCP for the CRM update and the email. Two bills, two jobs, no overlap to pay for twice.

**The agent answers questions about SEO performance for clients.** Treg if you need Semrush-grade data without a Semrush seat and you're under the volume where direct DataForSEO pricing wins. Remember Semrush itself is bring-your-own-key there.

**The agent runs internal ops.** Zapier MCP, assuming the apps are already connected. Check whether the SDK path fits your integration, since 1 task per call instead of 2 halves the cost of every action.

**The agent scrapes marketplaces or social platforms at volume.** Apify, priced per result or compute unit, with $5 a month of free usage to test.

**The agent needs a mix, and you want one token for the data side.** Treg, with your own keys registered for the vendors you already pay, because those calls never touch the balance.

Before you fund anything, confirm two things on Treg's own site: the current catalog size (Treg's pages said roughly 4,200 to 4,300 tools across 136 to 141 providers as of November 2026, and the number has moved every month), and whether the hosted service still carries the early-access terms with no uptime or support commitment. Both change the calculus more than a few tenths of a cent per call.

👉 [Start with the $1.00 credit and run one priced call before you top up](https://go.treg.to/frvps)
