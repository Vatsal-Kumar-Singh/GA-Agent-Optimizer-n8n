# Google Ads Multi-Agent Optimizer

> A production n8n workflow that audits Google Ads performance across 3 geos using 4 specialist LLM agents and a master orchestrator, then ships a prioritized action report to Slack.

**Author:** Vatsal · **Built for:** Peoplebox.ai (B2B SaaS, HR tech) · **Stack:** n8n · Anthropic Claude (Sonnet 4) · Windsor.ai · Google Ads · Slack

---

## The problem

Peoplebox runs Google Ads across India, US, and MENA for a Performance Management product. Each geo has different competitors, CPCs, ICPs, and language considerations (MENA includes Arabic-language campaigns). The weekly audit ritual looked like this:

1. Pull campaign / keyword / search-term reports from each account
2. Read through, geo by geo, looking for waste, opportunities, and competitor encroachment
3. Translate findings into recommendations a CMO would act on
4. Format into a digest, post in Slack

It took ~4 hours every Monday and the quality depended entirely on how alert the operator was that morning. Worse, the *cross-geo* insight — "MENA Arabic is outperforming US Search at 1/8 the CPA, shift budget" — almost never surfaced because no one was holding all three geos in their head at once.

## The solution

```mermaid
flowchart LR
    A[Manual Trigger<br/>Normal / Deep] --> B[Windsor.ai<br/>Campaigns + Keywords + Search Terms]
    B --> C[Tag & Group<br/>by Campaign Route]
    C --> D1[Agent: India Search]
    C --> D2[Agent: India PMAX]
    C --> D3[Agent: US Search]
    C --> D4[Agent: MENA Search]
    D1 --> E[Collect Agent Outputs<br/>Once for All Items]
    D2 --> E
    D3 --> E
    D4 --> E
    E --> F[Master Orchestrator<br/>Cross-geo synthesis]
    F --> G[Parse + Format]
    G --> H[Slack: Executive Digest]
    G --> I[Slack: Action Items]
```

A 19-node n8n workflow that:

- Pulls 7-day Google Ads data (campaigns, keywords, search terms) via Windsor.ai
- Routes each campaign to a **dedicated specialist agent** loaded with that geo's ICP, competitor map, market dynamics, and CPC/CPA expectations
- Aggregates agent outputs into a single **Master Orchestrator** call that produces the cross-geo synthesis (what's going right, what's going wrong, what to do)
- Posts two Slack messages: a 3-bullet executive summary and a prioritized action list tagged by approval level (auto / approval / CEO)

Mondays now take 5 minutes instead of 4 hours, and the cross-geo insights actually appear.

---

## AI / system design decisions

This section is where most of the engineering lives — the rest of the workflow is plumbing.

### 1. Four specialist agents, not one mega-prompt

The naive approach is one giant prompt: "here's all the data from all geos, tell me what's wrong." It fails for three reasons:

- **Context dilution.** India CPCs are ₹50–200; US CPCs are $5–25. A single agent loses calibration when both are in scope.
- **Competitor confusion.** Lattice and 15Five dominate the US discourse but are barely relevant in MENA. Keka and Darwinbox are the India competitors. A combined prompt treats them as equivalent.
- **Output collapse.** When asked to analyze 10+ campaigns at once, the model hedges and produces generic "consider improving CTR" recommendations.

Each agent gets a **focused system prompt** with:
- Its specific campaign IDs and names
- ICP for that geo (company size, titles, industries, pain points)
- Competitor list with positioning (e.g., "Keka does payroll+attendance, weak on PM depth")
- Realistic CPC/CPA bands for that market
- Language considerations (Arabic search terms, Hindi appearance)

The orchestrator then synthesizes across the specialists. This pattern is the LLM equivalent of [single-responsibility](https://en.wikipedia.org/wiki/Single-responsibility_principle) — each agent has one job, one context window, one set of priors.

### 2. Strict JSON output contracts

Every agent is forced into a JSON schema:

```json
{
  "agent": "india-search",
  "geo": "India",
  "alerts": [{"severity": "...", "message": "..."}],
  "auto_actions": [...],
  "approval_actions": [...],
  "search_term_classification": {...},
  "competitor_intel": [...]
}
```

The orchestrator expects:

```json
{
  "going_right": ["..."],
  "going_wrong": ["..."],
  "recommendations": ["..."],
  "auto_actions": [...],
  "approval_actions": [...],
  "ceo_actions": [...],
  "geo_comparison": {...},
  "budget_recommendations": [...]
}
```

No prose around the JSON. No markdown fences. The downstream Slack formatter assumes structured data — if the LLM hallucinates a different shape, the report breaks.

### 3. Defensive parsing — six fallback paths

Real production LLM systems don't trust the model. The `Collect Agent Outputs` node walks through six possible output formats before giving up:

```javascript
let rawText =
  j.content?.[0]?.text          // Raw Anthropic API response
  || j.output                   // n8n AI Agent node
  || j.text                     // Simple text field
  || j.response                 // Response field
  || j.message?.content         // Chat completion shape
  || null;                      // Already-parsed object: pass through
```

Then it strips markdown fences (`​```json`) before `JSON.parse`. If parsing still fails, the raw text is returned tagged as `raw_analysis` so downstream nodes can at least surface it instead of dropping the data silently.

### 4. The orchestrator never breaks the report

`Parse Orchestrator` ships with a complete fallback object — every field the Slack formatter expects, pre-populated with empty arrays and a clearly-marked error message. If the orchestrator fails entirely, the team still gets a Slack message that says "orchestrator failed, here's what to check," instead of a workflow that 500s silently and nobody notices until Wednesday.

This is the single most important production pattern in LLM systems: **the system must degrade gracefully, never silently.**

### 5. "Once for All Items" — the n8n gotcha that breaks fan-in patterns

The `Collect Agent Outputs` node has to be set to **"Run Once for All Items"** rather than the default "Once for Each Item." With the default, n8n executes the collector four times (once per agent output) and the orchestrator gets only the last one, not the union. This is the kind of detail you only learn by shipping — documented inline in the code so the next engineer doesn't repeat it.

### 6. Model selection

Claude Sonnet 4 for every node. Reasoning:
- The agents need strong instruction-following and JSON adherence over raw cleverness
- Cost matters at 5 calls per run × weekly cadence × multi-account expansion potential
- Sonnet's tool-use reliability is a hedge for the future when agents will fetch live Google Ads API data rather than pre-pulled snapshots

---

## GTM engineering decisions

### Why Windsor.ai, not the Google Ads API directly

Three reasons:
- **Multi-account abstraction.** Peoplebox runs India + Global Ads accounts. Windsor flattens both into a single GA4-aligned schema, including currency normalization.
- **No OAuth refresh hell.** Long-lived Windsor API key vs n8n re-authing Google OAuth periodically.
- **Aligned with existing stack.** Windsor is already wired into Looker dashboards and the n8n GSC reporting pipeline — adding another consumer didn't add a vendor.

The cost is freshness (Windsor data is ~24h lagged), which is fine for a weekly audit but would matter for an in-day alert system.

### Action tiering — auto / approval / CEO

Recommendations are tagged by what kind of human signoff they need:
- **auto_actions** — "add `[free template]` as negative keyword" → could be safely automated next iteration
- **approval_actions** — "pause India 360 Degree Review campaign, CPA 3.2× target" → needs the PPC owner to look
- **ceo_actions** — "shift $2K/week from US Search to MENA Arabic" → budget reallocation, founder call

This makes the Slack message *actionable* instead of a wall of analysis. The PPC owner knows what they can do today; the CEO knows what they have to weigh in on.

### Normal mode vs Deep mode

Two manual triggers feed different `mode` flags. **Normal** runs the standard weekly audit. **Deep** also pulls asset performance and asks PMAX agents to audit ad copy and propose replacement headlines. Deep is slower and burns more tokens, so it runs monthly instead of weekly.

### Slack-first, not dashboard-first

The temptation with this kind of system is to build a dashboard. Dashboards are pulled — people only see them when they remember to look. Slack is pushed — the audit lands in the team channel Monday at 9 AM and forces a 5-minute conversation. The activation rate on findings went from "sometimes" to "every week" once the output format flipped from email to Slack.

---

## Results

- **4 hours → 5 minutes** of weekly analyst time
- **Cross-geo insights surface for the first time** — week-1 of running this, the system flagged that MENA Arabic was acquiring leads at $34 CPA while US Search was at $187 with similar ICP fit, triggering a budget shift conversation that would not have happened otherwise
- **Zero silent failures** in 3+ months of running — defensive parsing has caught and surfaced every LLM format drift
- **Token cost:** ~$0.40 per weekly run (5 Sonnet calls, ~3K input / 1K output tokens each)

---

## Stack

| Layer | Tool | Why |
|---|---|---|
| Orchestration | n8n (self-hosted) | Visual debugging, code nodes when needed, cheap to run |
| LLM | Anthropic Claude Sonnet 4 | Instruction-following + JSON reliability |
| Data ingestion | Windsor.ai | Multi-account Google Ads abstraction |
| Notification | Slack (Block Kit) | Team channel, structured layout |
| Ad platform | Google Ads (India + Global accounts) | — |

---

## Repository structure

```
.
├── README.md            # You are here
├── workflow.json        # n8n workflow export (secrets scrubbed)
├── docs/
│   └── setup.md         # Step-by-step import + credential wiring
├── .env.example         # Required environment variables
├── .gitignore
└── LICENSE              # MIT
```

## Setup

See [`docs/setup.md`](docs/setup.md) for the full import flow. Short version:

1. Import `workflow.json` into n8n
2. Set environment variables from `.env.example` (Anthropic key, Windsor key)
3. Connect Slack credentials in n8n
4. Update campaign IDs in agent prompts to match your accounts
5. Run "Manual Trigger Normal" to test

---

## What I'd build next

If this were a v2 instead of a portfolio snapshot:

- **Live Google Ads MCP** — agents fetch their own data via tool calls instead of pre-pulled batches, enabling drill-down ("show me search terms for the alert you just raised")
- **Auto-execute the `auto_actions` tier** — small, safe changes (negative keyword adds, budget shifts under 10%) executed by an agent with audit logging, biggies stay manual
- **Eval harness** — golden set of past PPC audits with the "right" findings, run new orchestrator versions against it before deploying, track regression
- **Memory layer** — agent remembers last week's flags so it can say "this is the third week in a row India PMAX is over CPA target" rather than treating every audit as cold

---

## License

MIT — see [LICENSE](LICENSE)
