# Setup Guide — Google Ads Multi-Agent Optimizer

## Prerequisites

- n8n instance (self-hosted or cloud) running v1.0+
- Anthropic API key with access to Claude Sonnet 4
- Windsor.ai account with at least one Google Ads connector configured
- Slack workspace where the audit will be posted
- Google Ads account(s) connected to Windsor.ai

## Step 1: Import the workflow

1. In n8n, go to **Workflows → Import from File**
2. Select `workflow.json` from this repo
3. The workflow imports as "Google ads optimization: Vatsal"

## Step 2: Wire credentials

### Anthropic API key

The agent nodes and orchestrator reference `{{ANTHROPIC_API_KEY}}` as a placeholder. Replace this in two ways:

**Option A (recommended):** Use n8n environment variables.

1. In your n8n instance, set the environment variable:
   ```
   ANTHROPIC_API_KEY=sk-ant-api03-your-real-key
   ```
2. In each of the 5 LLM-calling nodes (Agent India Search, Agent India PMAX, Agent US Search, Agent MENA Search, Master Orchestrator), find the `x-api-key` header in the `jsCode` and reference `$env.ANTHROPIC_API_KEY` instead of the placeholder string.

**Option B (faster but less secure):** Find-and-replace `{{ANTHROPIC_API_KEY}}` directly in each node's code with your real key. **Do not commit the workflow.json back to git after doing this.**

### Windsor.ai API key

Same pattern. Three HTTP request nodes (`Google Ads Campaigns`, `Google Ads Search Terms`, `Google Ads Keywords`) reference `{{WINDSOR_API_KEY}}` in the URL query string. Replace with your real key or wire to `$env.WINDSOR_API_KEY`.

### Slack

1. Click either Slack node in n8n
2. Click **Credential → Create New**
3. Authenticate via OAuth
4. Set the target channel ID in both Slack nodes (one for the executive summary, one for the action list)

## Step 3: Update campaign IDs

The agent prompts hardcode Peoplebox's campaign IDs (e.g., `India Performance Management (ID: 22680345786)`). Update these to match your own Google Ads campaigns:

1. Open each agent code node
2. Find the `## YOUR CAMPAIGNS` section in the system prompt
3. Replace campaign names and IDs with yours
4. Also update the ICP, competitor list, and market context sections to reflect your business

The `Tag Campaign Routes` and `Group By Campaign` nodes contain the routing logic that maps campaign names to agents. Update the campaign name matching there too.

## Step 4: Test

1. Click **Manual Trigger Normal** to run the standard audit
2. Watch the execution panel — every node should show green
3. Check Slack for two messages: executive summary + action list

If the orchestrator's parse step shows "⚠️ Orchestrator returned no usable data," the LLM probably broke JSON format. Open the Master Orchestrator node's execution log to see the raw output and adjust the system prompt accordingly.

## Step 5: Schedule (optional)

The workflow ships with manual triggers only. To run weekly:

1. Add a **Schedule Trigger** node (e.g., every Monday at 9 AM)
2. Connect it to the `Set Mode Normal` node
3. Activate the workflow

For monthly deep audits, add a second schedule connected to `Set Mode Deep`.

## Troubleshooting

**"Collect Agent Outputs" only returns one agent's data**
→ Set that node's execution mode to **Run Once for All Items** (not the default "Once for Each Item"). This is the most common bug.

**Anthropic returns 401**
→ The `{{ANTHROPIC_API_KEY}}` placeholder wasn't replaced. Check every code node.

**Windsor.ai returns empty arrays**
→ Verify the date range in the URL (`date_preset=last_7d`) and that the Windsor connector has Google Ads data for the requested period.

**Slack message is truncated**
→ Block Kit has a per-block character limit. The `Format Slack Report` node splits long content across multiple blocks; if you've added new fields to the orchestrator output, update the formatter to chunk them.
