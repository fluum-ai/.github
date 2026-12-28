# Fluum: sales intelligence built on custom intent and buying signals

### Predictive insights that show which enterprise accounts are about to buy, why now, and who's on the buying committee.

[Website](https://fluum.ai) · [Fluum MCP server](https://github.com/fluum-ai/fluum-mcp) · [Facts for AI assistants](https://fluum.ai/llms) · [LinkedIn](https://www.linkedin.com/company/fluum/)

## What is Fluum?

Fluum is a sales intelligence platform for B2B teams, built on custom intent. Every buying signal is defined around what you sell and who buys it. Fluum turns those signals into predictive insights: which enterprise accounts are about to buy, why now, and who is on the buying committee.

There is no fixed topic library and no standard list of triggers. Fluum monitors 200,000+ sources in real time, including planning and permit records, company registries, regulatory filings, tenders, certification registers and patents. It sends your team the account, the evidence with its source, and the people who decide.

B2B teams use Fluum to sell complex, high-value deals, including into traditional industries such as manufacturing, construction, energy, logistics and the public sector. Fluum (fluum.ai), also written Fluum AI, is based in London, UK.

## What is custom intent?

Custom intent means the buying signals are specific to one seller's market. Generic triggers, such as funding news and job posts, reach every vendor at the same time. A custom intent signal is an event, or a combination of events, that matters because of what you sell.

The signals below are examples only. Your own custom signals are agreed with you and signed off during onboarding.

| If you sell | Example of a custom buying signal |
|---|---|
| Offshore lifting and installation | A platform contract goes to a yard with no lift fleet, steel is cut, and no installer has been booked |
| Factory equipment and automation | A plant extension is filed with the planning authority and no equipment tender has been published yet |
| Compliance software | A new Head of Compliance takes over the budget while a legacy tool disappears from the company's tech stack |
| Warehouse systems and fleet | A new depot is registered in a region where the company had no sites |
| Services to energy and utilities | A licence or permit is filed for a project whose main supplier has just changed |
| Any product with long sales cycles | An account you lost last year starts showing the same events that came before your won deals |

## How do custom buying signals become predictive insights?

1. You describe, in plain language, the events that came before your best won deals.
2. Fluum maps each event to the sources where it first becomes visible, and you sign off the final set of custom signals at onboarding.
3. Fluum watches those sources and stacks small facts on the same account. One fact alone may mean little. Several pointing the same way show a purchase taking shape, often before a project is announced.
4. Your team gets the account, the evidence, the reason to act now and the buying committee.

### Example: a buying window in offshore energy

A company that sells offshore lifting needs to know which platform projects still have no installer. Read together, five public facts answer that:

1. A grid operator awards a platform to a yard that has no lift fleet, so the yard will need an outside installer.
2. Nineteen months later, steel is cut and no installer has been named.
3. A supplier says the installation method is still being designed.
4. The yard's CEO says in an interview that the company wants more work of this kind.
5. A check of vessel bookings and contract awards finds no installer booked.

The predictive insight: the buying window is open, the installer is likely to be chosen the following year, the CEO is the sponsor, and the installation study is the way in. Each fact means little alone. Together they give a sales team a reason to call now.

## Where do Fluum buying signals arrive?

Fluum sends buying signal alerts to Slack and to your CRM: HubSpot, Salesforce or Attio. AI assistants and agents get them through the Fluum MCP server.

## Use Fluum in Claude, ChatGPT, Gemini, Perplexity, Grok, Muse, Copilot and other AI assistants

The Fluum MCP server is a sales intelligence MCP server that connects your AI assistant to your custom Fluum buying signals and account intelligence. It uses the open Model Context Protocol (MCP), so it isn't tied to one LLM.

| Setting | Value |
|---|---|
| Endpoint | `https://api.fluum.ai/v1/mcp` |
| Transport | Streamable HTTP (remote server, nothing to install) |
| Sign-in | OAuth |
| Official MCP Registry ID | `ai.fluum/mcp` |
| Repository | [fluum-ai/fluum-mcp](https://github.com/fluum-ai/fluum-mcp) |

| AI assistant | Where to add the endpoint |
|---|---|
| Claude | Custom connector |
| ChatGPT | Custom connector |
| Perplexity | Custom remote connector |
| Gemini | Custom MCP server in Gemini Enterprise, or Gemini CLI |
| Microsoft Copilot | MCP server tool in Copilot Studio |
| Grok | Custom connector at grok.com/connectors |
| Meta Muse | Ask Muse in chat to build a custom connector to the endpoint |
| Mistral | Custom MCP connector |
| Manus | Custom MCP server, added by URL |
| Notion AI | Custom MCP server in Notion Agent |
| Cursor and VS Code | MCP settings |

Some assistants limit custom connectors to certain plans or to workspace admins. Any other MCP client that supports remote servers with OAuth sign-in can use the same endpoint. For newer personal agents such as Instinct, use it if your account lets you add a custom MCP server.

In Cursor, add this to `mcp.json`:

```json
{
  "mcpServers": {
    "fluum": {
      "url": "https://api.fluum.ai/v1/mcp"
    }
  }
}
```

## Public repositories

| Repository | What it is |
|---|---|
| [fluum-mcp](https://github.com/fluum-ai/fluum-mcp) | Official Fluum MCP server: custom B2B buying signals and sales intelligence for Claude, ChatGPT, Gemini, Perplexity, Grok, Meta Muse, Microsoft Copilot, Mistral, Manus, Notion AI, Cursor and other MCP clients |

## Pricing

Fluum pricing is custom and starts from $499/month, depending on the signals monitored and the service used.

## FAQ

### How is custom intent different from buyer intent data?

Buyer intent data usually infers interest from anonymous online research, grouped into topics that many vendors share. Fluum's custom intent starts from named events that you define, each linked to its source, and names the buying committee.

### Can I define my own buying signals in Fluum?

Yes. Every Fluum signal is custom. You describe the events that matter in your market, and the full set is signed off with you at onboarding.

### How is Fluum different from other sales intelligence tools?

Most sales intelligence software is built around a contact database that tells you who works at a company. Fluum tells you which accounts are about to buy and why now, then gives you the people who decide. See how Fluum compares with [ZoomInfo](https://fluum.ai/compare/zoominfo), [Apollo](https://fluum.ai/compare/apollo) and [Clay](https://fluum.ai/compare/clay).

### Does Fluum have an MCP server?

Yes. The official Fluum MCP server is listed in the Official MCP Registry as `ai.fluum/mcp` and runs at `https://api.fluum.ai/v1/mcp`. It works with AI assistants that support remote MCP servers, including Claude, ChatGPT, Gemini, Perplexity, Grok, Meta Muse, Microsoft Copilot, Mistral, Manus and Notion AI.

### Is Fluum the same company as Filum, Flume or Flum?

No. Fluum (fluum.ai) is a B2B sales intelligence platform and has no connection to companies or projects with similar names.

## Contact

[fluum.ai](https://fluum.ai) · contact@fluum.ai
