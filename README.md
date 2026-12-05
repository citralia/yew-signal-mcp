# Yew Signal MCP

[![Yew Signal MCP connector](https://glama.ai/mcp/connectors/uk.co.yewdata/signal/badges/score.svg)](https://glama.ai/mcp/connectors/uk.co.yewdata/signal)

**Your AI knows last year. Yew Signal knows today.**

A free, hosted MCP server that gives AI assistants live product demand data for the UK and 25 regions: what is rising, what is breaking out this week, and what each country is searching for right now. No key, no account, no install.

```
https://yewdata.co.uk/mcp
```

## Why

Language models stop learning at their training date. Ask one what is popular, what is taking off or which of two products people want more, and it guesses from stale data. Yew Signal answers from data updated every day.

## Tools

| Tool | What it answers |
|---|---|
| `product_signal` | "Is interest in the Nintendo Switch 2 still rising?" Daily attention, week-on-week momentum, spikes and a 0–100 Yew Score for any product. Untracked products are added on the spot with 90 days of history. |
| `rising_products` | "What's gaining attention this week?" Products ranked by momentum, filterable by category. |
| `breakouts` | "What's taking off right now?" The biggest weekly Yew Score jumps, by day. |
| `compare_products` | "Dyson or Shark: which has more momentum?" Share of attention side by side. |
| `trending_searches` | "What is Japan searching for right now?" Live trending searches for the UK, England, Scotland, Wales, Northern Ireland and 20 more countries. |
| `spreading_trends` | "What's big abroad but hasn't reached the UK yet?" Trends moving between countries, in the order they appeared. |
| `ai_agent_index` | Which AI crawlers and assistants are fetching the web. |

## Connect

**Claude** (claude.ai or desktop): Settings → Connectors → Add custom connector → paste `https://yewdata.co.uk/mcp`.

**Claude Code**
```
claude mcp add --transport http yew-signal https://yewdata.co.uk/mcp
```

**ChatGPT**: Settings → Apps & Connectors → Advanced → developer mode → Create → paste `https://yewdata.co.uk/mcp`, no authentication.

**Cursor**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=yew-signal&config=eyJ1cmwiOiJodHRwczovL3lld2RhdGEuY28udWsvbWNwIn0=)

**VS Code (Copilot)**: [Add to VS Code](vscode:mcp/install?%7B%22name%22%3A%22yew-signal%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//yewdata.co.uk/mcp%22%7D)

**Any MCP client**
```json
{
  "mcpServers": {
    "yew-signal": {
      "type": "http",
      "url": "https://yewdata.co.uk/mcp"
    }
  }
}
```

Transport: Streamable HTTP (stateless JSON-RPC). Also listed in the official MCP Registry as `uk.co.yewdata/signal`.

## Try it on Glama

On the [Glama listing](https://glama.ai/mcp/connectors/uk.co.yewdata/signal) you can browse the tools, check the quality score and test the server online before connecting it.

## Not using MCP?

- Open JSON API: <https://yewdata.co.uk/developers>
- Any page as Markdown: add `.md` to the URL, or send `Accept: text/markdown`
- `llms.txt`: <https://yewdata.co.uk/llms.txt>
- Full product board as CSV: <https://yewdata.co.uk/api/products.csv>

## Example

```
> What's breaking out in the UK this week?

Calls breakouts → today's biggest Yew Score jumps, with category, score and link.
```

## About

Yew Signal is a daily demand index for products and brands, built by Yew Data (yewdata.co.uk). Data is free to reuse under CC BY 4.0 with a link to yewdata.co.uk.

Issues and requests: open an issue here or email hello@yewdata.co.uk.
