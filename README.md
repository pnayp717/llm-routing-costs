# LLM Routing: How It Works, What It Actually Saves, and When a Hosted Router Like Vynaris Beats Building Your Own

Most production LLM traffic doesn't need your best model. Password resets, "what's your refund policy," ticket classification, a quick rewrite — a model a tenth the size handles these fine, and every one of them billed at frontier rates is money burned for no quality gain. The FrugalGPT researchers put the economics bluntly back in 2023: API prices across popular models can differ by two orders of magnitude. LLM routing exists to collect that gap.

Routing is the middleware layer that sits between your application and every model provider you use. It inspects each request and decides which model answers it — frontier model for hard reasoning, small model for the easy stuff, escalation only when the cheap tier fails. The published results are real, but the headline numbers span an absurd range, from RouteLLM's 2× to FrugalGPT's 98% cost reduction, and where you land depends almost entirely on your own traffic mix. This piece covers what routing actually is, what the research measured, what building one yourself involves, and where a hosted gateway like Vynaris fits — with its complete current plan list, its fee structure computed properly, and a clear account of what you should verify yourself before spending anything.

One disclosure before anything else: links to Vynaris in this article are affiliate links. They don't change a single price quoted here — the fee schedule below applies whether you arrive through this page or type the address yourself. I recommend the $20 prepaid path at the end precisely because it keeps your first commitment small.

If you've already read enough comparison posts and just want to sign up, [👉 Vynaris's plans and pricing page is here](https://vynaris.com/?via=i7m8f9h4). Everything currently listed is in the table below; the reasoning follows it.

## The plans, completely

| Plan | Price | What's included | Buy |
| --- | --- | --- | --- |
| Prepaid credit | $20 / $50 / $100 / $250 / $500, one-time | Routed access at provider list price + 3% fee (drops to 1% after $500/mo); credit never expires; no overages | [ top up credit](https://vynaris.com/?via=i7m8f9h4) |
| S (monthly) | $20/mo | Adds $20 of API credit each month; unused credit rolls over | [ S plan](https://vynaris.com/?via=i7m8f9h4) |
| L (monthly) | $50/mo | $50 monthly credit + privately hosted reduced-refusal models; payable in Monero (+20%) | [ L plan](https://vynaris.com/?via=i7m8f9h4) |
| XL (monthly) | $150/mo | $150 monthly credit + hosted models; Monero option | [ XL plan](https://vynaris.com/?via=i7m8f9h4) |
| Enterprise (self-hosted) | $5,000/yr | Gateway installed on your own infrastructure, routing through your own provider contracts; installation, updates and security patches included | [ enterprise build](https://vynaris.com/?via=i7m8f9h4) |

The hosted models, available only on the L and XL plans and billed at published token rates with no routing fee on top:

- `vynaris/qwen3.6-35b-a3b-uncensored` — $1.00 per million input, $5.00 per million output, 128K context
- `vynaris/qwen3.8-27b-uncensored` — $1.00 / $7.00, 128K context
- `vynaris/deepseek-v4-flash-uncensored` — $2.00 / $11.00, 128K context
- `vynaris/glm-5.3-uncensored` — $5.00 / $20.00, 128K context

Billing notes that matter before you click: there is no free signup credit. Your balance starts at $0 and the first billable request needs at least a $20 top-up. Payments run through a merchant-of-record checkout (cards, wallets, local methods, stablecoins). Monero is accepted only on the L and XL plans at +20%, buys one month of credit with no renewal, and is final after two network confirmations. Unused prepaid credit is refundable on request minus processor fees.

## What LLM routing actually is

Picture a traffic cop between your application and your providers. Your app code never talks to a provider SDK anymore; it talks to the router, the router inspects the request, and the router decides where it goes — a frontier model for nuanced reasoning, a small open-weight model for classification, a local model for anything touching regulated data.

The decision happens at one of two points in the request lifecycle. Pre-generation routing fires before any tokens are generated, using features of the incoming prompt: length, detected intent, keyword matches, or an embedding similarity score against known query clusters. Post-generation routing — usually called a cascade — lets a cheap model attempt the response first, then escalates to a stronger model only if the answer fails a confidence or correctness check. Mature production systems combine both: cheap pre-filters weed out the easy cases, and a cascade catches whatever slips through.

Two adjacent details separate a real routing layer from a toy. The semantic cache belongs in front of the router, not behind it — a cache hit means the request never reaches routing logic at all, which is faster and cheaper than sending it to even the smallest model. And in multi-cloud setups spanning, say, Anthropic, OpenAI and a self-hosted Llama deployment, the router has to absorb provider-specific quirks — rate limits, token counting, context window sizes — into one consistent interface, so swapping a backend model doesn't mean rewriting application code.

## What the published numbers actually say

Three papers anchor the field, and each reports on its own benchmark and model pair — worth holding in mind before trusting any headline figure.

**FrugalGPT** (arXiv 2305.05176, 2023) formalized the LLM cascade: try a cheap model first, score its answer, escalate only if the score is low. On evaluated tasks it matched GPT-4's performance with up to 98% cost reduction, and in some settings beat GPT-4 accuracy by 4% at the same cost.

**RouteLLM** (LMSYS, arXiv 2406.18665) trained routers on human preference data to arbitrate between a strong and a weak model, reporting costs reduced by over 2× without compromising response quality. Two under-reported details: the routers, trained on a GPT-4-class vs Mixtral model pair, generalized to other pairs without retraining — and the entire cost/quality tradeoff compresses into a single calibrated threshold. On Chatbot Arena data, their calibration tool set the threshold at 0.11593 to route roughly half of calls to the strong model.

**Hybrid LLM** (ICLR 2024, arXiv 2404.14618) trained a router on predicted query difficulty and moved up to 40% of calls away from the large model with no measured quality drop.

More recent work keeps pushing accuracy: a 2026 NVIDIA paper (arXiv 2603.20895) routes on a model's internal prefill activations rather than surface features and closed 45.58% of the gap to an oracle router while saving 74.31% relative to the most expensive model.

The 2×-to-98% spread isn't the papers disagreeing. Savings decompose into three terms you can write on one line: what fraction of your traffic is genuinely easy, how much cheaper your small tier is than your big one, and how accurately the router tells them apart. The second term is easy to price concretely. On a request with 10,000 input tokens and 1,000 output tokens, Claude Opus 5.5 bills $0.06 ($4/M input, $20/M output). Sonnet does the same request for $0.03. Haiku 5.5 does it for $0.0015 — a 40× gap between top and bottom tier. So suppose 65% of your requests are Haiku-grade and a decent router correctly sends 80% of those down-tier: that's 0.65 × 0.80 × 0.975, roughly half your frontier spend recovered. Flip the traffic to an agent pipeline that's 90% hard planning calls, and the same router saves almost nothing while adding a hop.

There's one more economic trap, and it's quantifiable. If Sonnet answers that 10k/1k request for $0.03 but needs one retry to get it right, you've spent $0.06 — exactly one Opus call. On tasks where the cheap tier fails often, it isn't cheaper. This is why every serious routing design defaults uncertain cases to the stronger model rather than gambling.

For a reality check on the optimistic end, look at what a hyperscaler with unlimited telemetry commits to. Amazon Bedrock's Intelligent Prompt Routing advertises up to 30% cost reduction — within the Claude and Llama families only, with quality-matched routing between models like Claude 3.5 Sonnet and Claude 3 Haiku. When the most conservative managed offering on the market promises "up to 30%," the 98% headlines deserve your skepticism.

## The four signals a routing decision can use

Every production router decides on one or more of these, and each signal has a hard limitation the marketing tends to omit:

| Signal | Decides on | Cost per decision | Good at | Bad at |
| --- | --- | --- | --- | --- |
| Rules and metadata | Token count, user tier, tool required, language, SLA — plain code | Free, microseconds, deterministic | Hard constraints; fully explainable | Can't tell an easy question from a hard one by content; rules rot as traffic shifts |
| Embedding similarity | Which example-utterance group the query is closest to in vector space | One embedding call, tens of milliseconds | No training loop — add a route by adding example sentences; intent-shaped traffic | Measures topic, not difficulty. A billing question can be trivial or brutal |
| Learned router (RouteLLM-style) | A trained model predicts which tier answers well for this query | Small model forward pass; needs labeled or preference data | Directly optimizes quality-vs-cost; strongest published results | Training data effort; drift when models or traffic change; opaque |
| Calibrated decision model (Jev-style) | A typed choice plus a confidence trained to track accuracy | One non-autoregressive pass (~70–500 ms; $0.042 per million input tokens) | No training data; confidence you can threshold on | Calibration is weakest at mid-range confidence; prompt injection can move the verdict |

What actually ships in production is almost never one of these. It's a layering: rules first for hard constraints, one content signal for the long tail of paraphrased intent, a threshold with a safe default — anything uncertain goes to the stronger model — and logging on every decision. Survey work on dynamic multi-LLM routing finds most mature stacks converge on exactly this stack-up rather than any single technique.

## What building it yourself really involves

The demos make routing look like an afternoon. The parts nobody shows:

**The router's own hop costs latency.** In AWS's published sample implementation, a history question took about 0.53 seconds to classify and 0.25 seconds for Claude 3 Haiku to answer — 0.78 seconds total, more than half of it routing overhead. A math question took 0.59 seconds to classify plus 2.3 seconds on Claude 3.5 Sonnet, 2.9 seconds all-in. A common engineering target is keeping routing overhead under 10% of total request latency, and classifier-in-the-loop designs eat that budget quickly.

**Agents multiply the problem.** If your agent calls an LLM five times per user turn, you're making five routing decisions, each with its own cost and latency profile. A routing policy designed for single-shot requests misbehaves at step three, because the budget for step three depends on what happened in steps one and two. Optimizing only the first call means optimizing a fraction of your real spend.

**Even the open-source shortcut has gotchas.** RouteLLM is the best-documented starting point — its recommended matrix-factorization router trains on preference data and ships with threshold calibration and an evaluation harness. But the recommended routers still require an OpenAI API key to generate embeddings regardless of which model pair you route between; the default thresholds come from Chatbot Arena traffic, not yours; and the evaluation guidance is explicit that you should collect real production queries, because synthetic test cases rarely capture the messiness of actual user phrasing.

**The operations never end.** Per-route telemetry, a weekly or monthly recalibration cadence to catch query drift, a named owner for the routing policy, and a recurring review of the logs rather than waiting for a cost spike to force the conversation. Watch the fallback rate as a leading indicator: when it rises, your cheap tier is drifting out of sync with what users are actually asking, and it shows up weeks before a quality complaint does. The most common failure in practice isn't picking the wrong strategy — it's picking the right one and then never revisiting it as traffic evolves.

## When a router isn't worth it yet

Three signals say it's time. Your model spend has grown enough that a 20–30% reduction matters to the business. You're exposed to real risk from depending on a single provider. Or you have latency requirements that no single model can meet across your full range of query complexity. If none of those apply, a router adds operational overhead without payoff, full stop.

And if only the first applies — the spend is real but you're a small team without an ML person to own recalibration — that's precisely the case for buying the pattern instead of staffing it.

## How Vynaris puts the pattern to work

Vynaris, built by Wavicle.tech and led by Dhrumil Barot (who puts his name, direct email and social profiles on the site), started as an internal tool: their own agent workloads kept paying frontier-model money for tool calls that an 8B model handled fine, so they wrote a router for themselves and productized it.

The mechanics, as documented on their API reference:

- It's an OpenAI-compatible endpoint at `https://api.vynaris.com/v1`, and the Anthropic SDK works through a base-url override. Adopting it means changing one line; leaving means changing it back. There's no proprietary client and no lock-in by construction.
- Set the model to `auto` and the router decides. Or request a frontier model by name and let it transparently right-size — if it substitutes a cheaper model, the substitution is disclosed in the response. No silent downgrades.
- Every response carries a cost receipt: a `vynaris` JSON block with the request ID, the requested model, the model that actually served it, what it cost, and what the same tokens would have cost at the requested model's list price — plus matching response headers. This is the most useful idea in the product. Instead of trusting anyone's benchmark, including theirs, you read the receipts on your own traffic and compute your own savings. A per-request ledger is exportable.
- Vynaris describes its routing posture as quality-safe: requests start from a frontier pool and route down only when exact-version eval evidence certifies a cheaper model for that task, consistent with the default-to-stronger-model principle the research converged on.
- Spend is controlled: prepaid credit, per-key caps, and requests that stop at a zero balance rather than generating overage bills — with streams never cut mid-completion, so at most one in-flight request can run past the balance.
- For teams that script everything: a POST to `/v1/accounts` returns a provisional key that a human verifies and funds, and `/v1/ping` confirms your key works from inside your own environment.

## The toll, calculated

Routed requests bill at the provider's list price plus 3% on the first $500 of monthly usage, then 1% for the rest of the month. Nobody seems to have worked out what that blends to, so here it is:

- At $500/month: $15 in fees — 3.0%
- At $2,000/month: $15 + $15 = $30 — 1.5%
- At $5,000/month: $15 + $45 = $60 — 1.2%
- At $10,000/month: $15 + $95 = $110 — 1.1%

The more you route, the closer the toll gets to 1%. Against tier price gaps of 4× to 40×, that's rounding error. The one case where it isn't: if your traffic barely routes at all — everything lands on the strong model — then the fee is the only thing you're paying for, and the receipts will show you that immediately. That's a feature of the transparency, not a bug in the pricing.

Hosted models on the L and XL plans skip the toll entirely; they bill at the published token rates listed above.

## Where you should stay skeptical

Vynaris is an early beta, and the strongest claim on its homepage — 96–98% savings measured on live routed requests against list price — is the vendor's own figure. It is not independently auditable yet; a public live-stats page is listed as coming, not live. The published cascade research supports the method. It does not certify this specific implementation, which is exactly why the per-request receipts are the thing to use: they let you verify on your own traffic rather than take anyone's word.

For data sensitivity: on the privately hosted models, Vynaris states prompt and output bodies are never persisted. For routed traffic, requests are served by the upstream provider you would have called anyway, and Vynaris doesn't publish a separate retention policy for that path. If data residency is a hard constraint, look at the $5,000/year self-hosted build — it runs on your infrastructure, routes through your own provider accounts at your rates, and Vynaris never appears in your compute bill.

Skip Vynaris entirely if you need an established vendor with a track record and compliance paperwork, if you always want one specific model, or if you can't send traffic through a third-party gateway. And skip routing itself — with any product — if your traffic is nearly all hard. An agent pipeline where every call needs frontier reasoning gives a router nothing to save and one more hop to add.

## Straight answers

**Will routing degrade my response quality?** The failure mode is a hard query landing on a cheap model. The mitigations are the ones above: safe defaults to the stronger model, thresholds calibrated on real traffic, and receipts naming `served_model` versus `requested_model` on every response so you can audit regressions from your own logs instead of hoping.

**How much code change does adopting it take?** One line — the base URL and key, with the model field set to `auto` (or leave your existing model names and let right-sizing handle it). The API keys are shown once at creation, so store yours properly.

**What happens to my money if I leave, or if the company folds?** Unused prepaid credit is refundable on request minus processor fees, and the published shutdown terms are 90 days' notice with unused credits refunded. Because the API is OpenAI-compatible, switching back to any direct provider is a one-line base-url change.

**Do I have to accept whatever model the router picks?** No. You can request a specific frontier model by name and keep it, or use `auto` and read the receipt to see what served each request. Both paths disclose the served model.

**Is there a free trial?** No — balance starts at $0 and the first billable request requires a top-up of at least $20.

## The short verdict

LLM routing is one of the few cost optimizations in this field with a research base rather than a marketing base: three peer-reviewed or widely cited results, a consistent production architecture, and a known failure mode that's manageable with safe defaults and logging. The method is proven. The productization is young, and Vynaris is honest about that — no proprietary client, no lock-in, no overage traps, and a refund path for unused credit.

What makes it worth a small bet despite beta status is the receipt mechanism. It converts the trust question from "do I believe their benchmark" into "what did my own traffic do last week," which is a question you can actually answer. [👉 Start with the $20 prepaid tier](https://vynaris.com/?via=i7m8f9h4), point a slice of real traffic at `model: auto`, read the ledger after a week, and you'll know more about your routing savings than any published paper can tell you. If the receipts show your traffic is mostly easy queries, the math above says the savings will be too.
