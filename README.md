# BookingKoala API integration and MCP server: connect BookingKoala to ChatGPT, Claude and any AI agent

BookingKoala API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in BookingKoala account: bookings, quotes, customers, providers, charges and invoices, on the same screens your login opens. Cotlet has 18 ready BookingKoala tools for AI agents, and the Cloud Browser does the rest. No developer and no BookingKoala API key needed. Cotlet is independent and is not affiliated with BookingKoala.

**Does BookingKoala have an API or an MCP server?** BookingKoala has no public, documented API (checked 22 Nov 2026). The API key in Settings > General > Apps and Integrations only connects its Zapier and Make apps, which give triggers such as New Booking, New Quote and Booking Charged; owners say Zapier cannot reschedule a booking or mark it as paid. "Open API" is the most-voted request on BookingKoala's idea board. BookingKoala has no MCP server and no ChatGPT or Claude app.

## What cleaning and home service owners ask their AI to do in BookingKoala

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Quote from a new lead | "Make a quote for this new lead from her message and email her the booking link. Show me first." | When a lead comes in |
| Quotes that did not book | "List quotes sent this week that were not booked and draft a follow-up text for each. Send nothing yet." | Weekly |
| Unassigned bookings | "Show tomorrow's unassigned bookings and suggest a provider for each. Assign them after my OK." | Daily |
| Double bookings | "Check next week's schedule for overlapping jobs per provider and tell me which to move." | Daily |
| Reschedule | "Move the Johnson clean to next Tuesday at 10:00 and check the provider is free." | When a customer asks |
| Weekly numbers | "Give me last week's revenue, tips, provider pay, bookings and declined charges." | Weekly |
| Declined charges | "List bookings with declined or pending charges and draft a message to each customer." | Daily |
| Provider pay | "Total each provider's pay and hours from last week's bookings for payroll." | Weekly |
| Bookings in a spreadsheet | "Put every booking from this month in a spreadsheet with customer, service, provider and price." | Your own endpoint, called from Google Sheets |
| Review requests | "List customers whose job was completed yesterday and draft a Google review request for each. Send nothing yet." | Daily |
| New customers to GoHighLevel | "Add this week's new BookingKoala customers to GoHighLevel as contacts with their next booking." | Your own endpoint, called from GoHighLevel or n8n |
| Unpaid invoices | "List unpaid invoices older than 7 days and resend them after my OK." | Weekly |
| Leaving BookingKoala | "Export all my customers, bookings, quotes and invoices before I switch to another system." | Once |

Your AI asks you before it books, reschedules, sends a quote or an invoice, or changes anything. A refund waits for your OK on each call, and Cotlet never charges a card for you.

## Your own BookingKoala API, built with Cotlet

BookingKoala gives you no public API, only Zapier and Make triggers. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, GoHighLevel, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `bookings-for-day` | bookings for a date with customer, service, provider, price and status |
| `unassigned-bookings` | bookings that have no provider yet |
| `open-quotes` | quotes sent but not booked, with customer and price |
| `new-customers` | customers added since a date, with email and phone |
| `declined-charges` | bookings with declined or pending charges |
| `provider-pay` | pay and hours per provider for a period |
| `weekly-summary` | revenue, tips, provider pay, bookings and ratings for a period |
| `unpaid-invoices` | invoices with amount due and days since sent |
| `assign-provider` | assigns a provider or team to a booking (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/bookings-for-day \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=bookingkoala

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to BookingKoala once in your Cloud Browser, then add Cotlet to your AI.

### Claude

Settings → Connectors → Add custom connector, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev.

### ChatGPT

Open Plugins in ChatGPT, choose Create as a plugin, paste `https://cotlet.dev/mcp/v1` and sign in with Cotlet.dev. No API key needed.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its BookingKoala tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"bookingkoala":{"command":"uvx","args":["bookingkoala-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t bookingkoala-mcp .
docker run -i --rm -e COTLET_API_KEY bookingkoala-mcp
```

Tools: `bookingkoala_guide`, `bookingkoala_status`, `bookingkoala_open`, `bookingkoala_read`, `bookingkoala_click`, `bookingkoala_type`, `bookingkoala_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install bookingkoala-mcp        # or run it once: uvx bookingkoala-mcp connect
bookingkoala-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 bookingkoala_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 bookingkoala_agent.py status    # is BookingKoala ready in your Cotlet.dev account
python3 bookingkoala_agent.py guide     # BookingKoala screens and sign-in link
python3 bookingkoala_agent.py read      # open BookingKoala, read the page, close the browser
python3 bookingkoala_agent.py tools     # list Cotlet.dev tools
python3 bookingkoala_agent.py serve     # start the stdio MCP server (same as no argument)
```

## Questions from BookingKoala owners
**Does BookingKoala have an API?**

Not a public one (checked 22 Nov 2026). The API key in Settings > General > Apps and Integrations only connects Zapier and Make, and "Open API" is the most-voted request on BookingKoala's idea board. With Cotlet you build your own endpoints that work in your signed-in BookingKoala account.

**Can Zapier reschedule a BookingKoala booking or assign a provider?**

BookingKoala's Zapier app gives triggers such as new bookings, quotes and charges, not those actions. With Cotlet your AI reschedules bookings, assigns providers and sends quotes after your OK, and you can call them as your own endpoints from Zapier or Make.

**Is there an official BookingKoala MCP server or ChatGPT app?**

No. BookingKoala has no MCP server and no ChatGPT or Claude app. Cotlet is unofficial and works in the ChatGPT and Claude apps and in any MCP client.

**How do I connect BookingKoala to GoHighLevel?**

Build a `new-customers` endpoint and call it from a GoHighLevel workflow, n8n or Make on a schedule. Add `bookings-for-day` to bring booking status back into GoHighLevel.

**How do I add every BookingKoala booking to Google Sheets?**

BookingKoala's Zapier and Make triggers add new bookings as they come. For past bookings, changes and provider pay, build a `bookings-for-day` or `provider-pay` endpoint and call it from Google Sheets.

**Can AI send me a weekly summary of revenue, tips and provider pay?**

Yes. Your AI reads the dashboard and charges in your account and sends you revenue, tips, provider pay, bookings and declined charges for the week.

**Can AI ask for a Google review after each completed job?**

It lists yesterday's completed jobs and drafts a review request for each customer. Nothing goes out until you say yes.

**Can an AI agent stop double bookings?**

It checks the schedule per provider for overlapping jobs and tells you which ones to move. It moves a booking only after your OK.

**How do I export all my customers and bookings before I switch?**

Your AI downloads your customers, bookings, quotes and invoices from the screens your login opens, so you keep everything when you move.

**Is there an owner app for BookingKoala on my phone?**

BookingKoala's mobile app is for providers. With Cotlet, the ChatGPT and Claude apps on your phone can check and change bookings for you.

## Find it on

- [BookingKoala MCP server on Cotlet.dev](https://cotlet.dev/integrations/bookingkoala-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=bookingkoala&utm_content=find)
- [Does BookingKoala have an API or MCP server?](https://cotlet.dev/api-mcp-status/bookingkoala?utm_source=github&utm_medium=readme&utm_campaign=bookingkoala&utm_content=find)
- [PyPI package bookingkoala-mcp](https://pypi.org/project/bookingkoala-mcp/)

## More home service apps on Cotlet

- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Tradify MCP](https://github.com/cotlet-connect/tradify-mcp)
- [Joist MCP](https://github.com/cotlet-connect/joist-mcp)
