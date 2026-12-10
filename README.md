<p align="center">
  <img src="https://openscraper.ai/favicon-512x512.png" alt="OpenScraper" width="96" height="96">
</p>

<h1 align="center">Google Maps MCP Server · OpenScraper</h1>

<p align="center">
  Ask Claude, ChatGPT, Cursor or any MCP client for the businesses of a city, with their <b>verified emails</b> and their <b>reviews</b>, and get an Excel or CSV file.<br>
  No Google API key. From $0.15 per 1,000 places.
</p>

<p align="center">
  <a href="https://openscraper.ai/google-maps-mcp">Website</a> ·
  <a href="https://openscraper.ai/dashboard/mcp">Get $2 of free credit</a> ·
  <a href="https://openscraper.ai/mcp.md">Full MCP docs</a> ·
  <a href="https://openscraper.ai/pricing">Pricing</a>
</p>

---

## Server

| | |
| --- | --- |
| Transport | `streamable-http` (remote, hosted) |
| URL | `https://mcp.openscraper.ai/mcp` |
| Auth | OAuth 2.1 (sign in to OpenScraper in the browser), **or** `Authorization: Bearer sk_live_...` |
| Stdio | Through [`mcp-remote`](https://www.npmjs.com/package/mcp-remote), for clients that only run local servers |

The server is hosted by OpenScraper: there is nothing to install or run. This repository holds its documentation, its manifest ([`server.json`](server.json)) and its logo. Scrapes run on OpenScraper's infrastructure and are billed to your OpenScraper account.

## Environment variables

None are needed with OAuth: the client opens an OpenScraper sign-in page the first time you use it.

To connect with an API key instead:

| Variable | Required | Description |
| --- | --- | --- |
| `OPENSCRAPER_API_KEY` | Only without OAuth | Your OpenScraper API key (`sk_live_...`), from [the dashboard](https://openscraper.ai/dashboard#api-keys). Sent as `Authorization: Bearer <key>`. Never commit it. |

## Installation

### Any client that accepts a remote MCP server (OAuth)

```json
{
  "mcpServers": {
    "openscraper": {
      "type": "streamable-http",
      "url": "https://mcp.openscraper.ai/mcp"
    }
  }
}
```

### With an API key (stdio, through mcp-remote)

Requires [Node.js](https://nodejs.org).

```json
{
  "mcpServers": {
    "openscraper": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://mcp.openscraper.ai/mcp",
        "--header", "Authorization:Bearer ${OPENSCRAPER_API_KEY}"
      ],
      "env": { "OPENSCRAPER_API_KEY": "sk_live_..." }
    }
  }
}
```

### Claude (claude.ai, Desktop, mobile)

**Settings → Connectors → Add custom connector**, name it "OpenScraper", paste `https://mcp.openscraper.ai/mcp`, click **Connect** and approve.

### Claude Code

```bash
claude mcp add --transport http openscraper https://mcp.openscraper.ai/mcp
```

Then run `/mcp`, select **openscraper** and choose **Authenticate**.

### Cursor

In `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "openscraper": { "url": "https://mcp.openscraper.ai/mcp" }
  }
}
```

### ChatGPT

Turn on **Developer mode** (Settings → Security and login), then on [chatgpt.com/plugins](https://chatgpt.com/plugins) click **+ → Add custom MCP server**, paste the URL and pick **OAuth**.

Guides for VS Code, Grok, Mistral Le Chat, Antigravity CLI and the OpenAI API: <https://openscraper.ai/google-maps-mcp>.

## Tools

Google Maps tools:

| Tool | What it does |
| --- | --- |
| `googlemaps_options` | Google Maps categories (in French or English) and places of the world, to build an exact search. |
| `googlemaps_area_urls` | The search URLs that cover a city, a district or a postcode, sized by its density ($0.49 / 1,000 areas). |
| `estimate_cost` | The price of a run before launching it: typical cost and upper bound. |
| `preview_sample` | A small real sample (25 rows at most), to check the data. |
| `run_scrape` | Launch a run: `googlemaps_matrix` (places, up to 10,000 per run) or `googlemapreviews_matrix` (reviews). |
| `run_batch` | Launch several runs at once. |
| `get_run` / `list_runs` / `cancel_run` | Live progress, a 5-row preview, cancellation. |
| `export_results` | A download link for every row, Excel, CSV or JSON, valid 24 hours. |
| `find_emails` | The contact emails and social links that websites publish. |
| `verify_emails` | The deliverability of a list of emails. |
| `get_balance` | Your remaining credit. |
| `list_schedules` / `create_schedule` / `run_schedule_now` | Recurring runs (every morning, every week…) replayed without the assistant. |

The same server also exposes OpenScraper's other scraping tools (any website, Leboncoin, projects…): call `list_modules` to see them all.

## Example prompts

- "Use OpenScraper to find the bakeries in central Lyon on Google Maps, 20 at most, with the email published on their website, and verify those emails. Then give me a CSV."
- "List every restaurant in Nantes."
- "Get the latest 500 reviews of these three hotels and summarize the complaints."
- "Which of these bakeries have more than 500 reviews and a rating below 4.5?"
- "Rerun this search every Monday at 7 a.m. and email me the file."

## Data you get

**Places:** `name`, `category`, `address`, `city`, `postal_code`, `phone`, `website`, `email`, `emails`, `email_status`, `email_score`, `facebook`, `instagram`, `booking_url`, `rating`, `review_count`, `opening_hours`, `lat`, `lng`, `place_id`, `maps_url`.

**Reviews:** `rating`, `text`, `language`, `text_translated`, `published_at`, `owner_reply`, `owner_reply_at`, `reviewer_name`, `review_url`, `place_name`, `place_rating`, `place_review_count`…

## Pricing

| Data | With a subscription | Without |
| --- | --- | --- |
| Google Maps places | $0.15 / 1,000 | $0.19 / 1,000 |
| Emails + social links | $0.42 / 1,000 places with a contact | $0.53 / 1,000 |
| Email verification | $4 / 1,000 emails | $5 / 1,000 |
| Google Maps reviews | $0.071 / 1,000 | $0.089 / 1,000 |

$2 of free credit on sign-up, no credit card. Details on the [pricing page](https://openscraper.ai/pricing).

## Support

Bugs and requests: [open an issue](../../issues), or ask your assistant to call the `send_feedback` tool.

## License

The documentation in this repository is under the [MIT License](LICENSE). The hosted service is subject to [OpenScraper's terms](https://openscraper.ai/terms).
