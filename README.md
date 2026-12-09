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

## What you can ask your AI to do in BookingKoala

These are real jobs BookingKoala users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in BookingKoala account.

### Bookings and scheduling

#### How do I sync every BookingKoala booking to Google Calendar, including edits and cancellations, so my calendar stays in step?

Yes. BookingKoala has a Google Calendar sync setting, and owners report edits and cancellations drifting. With Cotlet, an automation compares upcoming bookings with your Google Calendar every hour in the cloud and fixes the events that differ. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare next week's BookingKoala bookings with my Google Calendar and list events that are missing, moved or cancelled. Show me before fixing."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### Can an AI agent check my BookingKoala schedule and stop double bookings or overlapping jobs?

Yes. With Cotlet, your agent reads each provider's bookings for the coming days in your signed-in BookingKoala, lists overlaps and proposes who could take each job. Reassigning a provider waits until you say yes.

Ask your agent: "Read next week's BookingKoala bookings per provider, list any overlapping jobs and suggest which free provider could take each one."

As an API endpoint: Yes. Save the overlap check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### Can AI mark a BookingKoala booking as paid or reschedule it for me?

Yes. BookingKoala's Zapier app gives triggers, not these actions. With Cotlet, your agent reschedules a booking or marks a payment received in your signed-in account. Charging cards stays in BookingKoala. Nothing is changed until you say yes to the action once. After that it runs on its own.

Ask your agent: "Reschedule the BookingKoala booking for Dana Whitfield to Friday at 10:00 and show me the change before saving. Do not charge anything."

#### How do I get an owner app for BookingKoala so I can change bookings from my phone?

Yes. BookingKoala's mobile app is for providers and owners ask for an admin app on its idea board. With Cotlet, you ask ChatGPT or Claude on your phone to check or change bookings in your signed-in account. Nothing is changed until you say yes to each kind of change once. After that it runs on its own.

Ask your agent: "Show me today's BookingKoala bookings with provider and address, and move the 2 pm job to tomorrow if I say yes."

### Leads and quotes

#### Can AI create a quote in BookingKoala from a new lead and email the customer a personalized booking link?

Yes. BookingKoala has a Send a quote screen. With Cotlet, your agent reads the new lead, builds the quote in your signed-in account and drafts the email with the booking link. Nothing is sent until you say yes.

Ask your agent: "Read my newest BookingKoala lead, build a quote for the service they asked about and draft the email with the booking link. Do not send it."

As an API endpoint: Yes. Save the quote step as an endpoint in Cotlet and call it from a form tool, n8n, Make or Zapier for each new lead.

#### Can AI follow up with people who abandoned the BookingKoala booking form by text or email?

Yes. BookingKoala's Leads module has an Abandoned Cart (hot leads) funnel. With Cotlet, your agent reads those leads in your signed-in account and drafts a short text or email for each. Nothing is sent until you say yes.

Ask your agent: "List today's abandoned BookingKoala booking leads and draft a short follow-up text for each with a link to finish the booking."

As an API endpoint: Yes. Save the leads check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier.

#### How do I connect BookingKoala to GoHighLevel so new leads, customers and booking status move both ways?

Yes. BookingKoala has no native GoHighLevel link. With Cotlet, an automation copies new leads and customers between BookingKoala and GoHighLevel every 15 minutes in the cloud, both signed in in your Cloud Browser, and updates booking status. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare new BookingKoala customers with GoHighLevel contacts and list the ones missing in GoHighLevel. Show me before adding them."

As an API endpoint: Yes. Save the sync as an endpoint in Cotlet and call it every hour from n8n, Make or Zapier.

#### How do I embed the BookingKoala booking form and customer login into my WordPress or Wix site without the booking summary breaking?

Not on its own. BookingKoala has help pages for embedding its forms. Cotlet works in the signed-in apps and does not edit your website's code. Your agent can read your embed settings in BookingKoala and your page in WordPress or Wix, and tell you what differs.

Ask your agent: "Read my BookingKoala embed settings and the Wix page that holds the form and list what could make the booking summary not float."

### Texts, reviews and reports

#### How do I make BookingKoala text customers from my own Twilio or GoHighLevel number, and what do I need to register first (A2P 10DLC)?

Not on its own. BookingKoala uses your own Twilio account for texts. Cotlet does not send SMS itself and does not register numbers for you. Your agent can read your Twilio and BookingKoala settings and tell you which steps are missing. Nothing changes until you say yes.

Ask your agent: "Read my BookingKoala SMS settings and my Twilio console and list what is missing for texts to send, including A2P registration status."

#### Can I connect BookingKoala to OpenPhone or another business phone so I can text customers two ways from one inbox?

Not on its own. BookingKoala's help centre shows no two-way text inbox. With Cotlet, your agent can copy a customer's booking details into your phone app, signed in in the same Cloud Browser, and draft the text. Nothing is sent until you say yes.

Ask your agent: "Find the BookingKoala customer Dana Whitfield, read her next booking and draft a reminder text I can send from OpenPhone."

#### Can AI ask for a Google review after each completed BookingKoala job and thank 5-star customers?

Yes. BookingKoala has automatic reviews that turn an internal rating into an external review link. With Cotlet, your agent lists completed jobs and ratings in your signed-in account and drafts thank-you messages for 5-star customers. Nothing is sent until you say yes.

Ask your agent: "List BookingKoala jobs completed this week with their rating and draft a short thank-you for every 5-star customer with my Google review link."

As an API endpoint: Yes. Turn the review check into an endpoint in Cotlet and call it at the end of each day from n8n, Make or Zapier.

#### Can AI send me a weekly summary of revenue, tips, provider hours and declined charges from BookingKoala?

Yes. BookingKoala has Reports and Booking Time Logs. With Cotlet, your agent reads revenue, tips, provider hours and declined charges for the week in your signed-in account and writes one short summary for you.

Ask your agent: "Summarise last week in BookingKoala: revenue, tips, provider hours and declined charges. Point out anything unusual."

As an API endpoint: Yes. Save the summary as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to email it to you.

#### How do I use Zapier or Make to add every new BookingKoala booking as a row in Google Sheets for payroll and reporting?

Yes. BookingKoala has Zapier and Make apps and a Google Sheets sync. With Cotlet, your agent reads the day's bookings in your signed-in account and adds one row per booking to your sheet, signed in in the same Cloud Browser. Nothing is added until you say yes.

Ask your agent: "Read today's BookingKoala bookings and add a row per booking to my Google Sheet with customer, provider, date, service and price."

As an API endpoint: Yes. Save the day's booking read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

### Accounting and provider pay

#### How do I connect BookingKoala to QuickBooks Online so invoices and payments land in my books without retyping?

Yes. BookingKoala has a QuickBooks overview and an Invoices module. With Cotlet, an automation reads new invoices and payments in BookingKoala every day and adds the missing ones in QuickBooks, both signed in in your Cloud Browser. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Compare this month's BookingKoala invoices and payments with QuickBooks Online and list the ones missing in QuickBooks. Show me before adding any."

As an API endpoint: Yes. Save the comparison as an endpoint in Cotlet and call it every week from n8n, Make or Zapier.

#### How do I automate weekly cleaner pay from BookingKoala time logs and send the payouts?

Partly. BookingKoala has Booking Time Logs and a Provider payments section. With Cotlet, your agent totals each provider's hours and pay every week in your signed-in account and gives you a table or Google Sheet. An automation can run it weekly in the cloud. Cotlet does not send the payouts, you do that yourself.

Ask your agent: "Total each provider's hours and pay in BookingKoala for last week from the Booking Time Logs and give me a table for payroll."

As an API endpoint: Yes. Save the weekly totals as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

### Exports and switching

#### How do I export all my customers and bookings from BookingKoala to CSV before I switch to another system?

Yes. BookingKoala exports customers and providers to CSV and has a bigger bookings CSV since its August 2026 release. With Cotlet, your agent pulls customers, providers and bookings from your signed-in account into one spreadsheet.

Ask your agent: "Export all my BookingKoala customers, providers and bookings into one spreadsheet with a sheet for each."

As an API endpoint: Yes. Save the export as an endpoint in Cotlet and call it every month from n8n, Make or Zapier to keep a backup in Google Sheets.

#### How do I import my customer list from ZenMaid or Launch27 into BookingKoala?

Yes. BookingKoala has a customer import tool for CSV files. With Cotlet, your agent reads the customers in your signed-in ZenMaid or Launch27, shapes them into the import columns and runs the import in BookingKoala. Nothing changes until you say yes.

Ask your agent: "Read my customers from ZenMaid, build a BookingKoala import file and show me the first ten rows before importing."

#### How do I move off BookingKoala without losing my domain, my Google ranking or my customer data?

Partly. Cotlet cannot transfer a domain or move Google rankings. With Cotlet, your agent exports customers, providers and bookings from your signed-in BookingKoala and lists the pages and forms on your site that point to it. It only reads.

Ask your agent: "Export my BookingKoala customers and bookings and list the pages on my website that embed BookingKoala forms or link to it."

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
