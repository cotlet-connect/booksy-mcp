# Booksy API integration and MCP server: connect Booksy to ChatGPT, Claude and any AI agent

Booksy API integration and MCP server, unofficial, by Cotlet. Your AI works in your own signed-in Booksy account: the calendar, clients, appointments, no-show fees and deposits, Boost, reviews and reports, on the same screens your login opens. No developer and no Booksy API key needed. Cotlet is independent and is not affiliated with Booksy.

**Does Booksy have an API or an MCP server?** Booksy's API is for partners only, with partner-issued keys (checked 23 Nov 2026); a business owner gets no API key. Booksy has no Zapier or Make app. Its ChatGPT app, launched in the US on 23 Oct 2026, is for clients who book, not for the business, and its AI Receptionist answers the phone in early access. Booksy's help center says a copy of your client list comes by emailing support.

## What barbers, salon owners and beauty pros ask their AI to do in Booksy

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tomorrow's confirmations | "List tomorrow's appointments with client phone numbers and draft a WhatsApp confirmation for each. Send nothing yet." | Daily |
| Empty slots tomorrow | "Which slots are empty tomorrow per barber, and which regular clients could take them?" | Daily |
| Clients who stopped booking | "Find clients who have not rebooked in 6 weeks and draft a message for each." | Weekly |
| No-shows and deposits | "List this month's no-shows and failed cancellation fees, and the clients I should ask for a deposit." | Monthly |
| Boost clients to dispute | "List this month's Boost charges and mark the clients who were already mine, so I can claim them back." | Monthly |
| Review requests | "List today's checked-out clients and draft a Google review request for each." | Daily |
| Staff commission for payroll | "Download last week's sales per staff member with commission and tips for payroll." | Weekly |
| Income for your accountant | "Export this month's income, fees and tips to a spreadsheet for my accountant." | Monthly |
| Bulk price change | "Raise all fade services by $5 and show me the new prices before you save." | When prices change |
| Appointments in a spreadsheet | "Put each day's appointments in my Google Sheet." | Your own endpoint, called from Google Sheets |
| Client list out | "Export my full client list with phone numbers and visit history to a spreadsheet." | When you need it, or before you switch |

Your AI asks you before it sends, books or changes anything. Payments stay in your hands: Cotlet refuses payments.

## Your own Booksy API, built with Cotlet

Booksy gives business owners no API key: its API is for partners only. With Cotlet you build your own: your AI does the job once in your Cloud Browser, you save it as an endpoint, and you call it from Google Sheets, WhatsApp tools, QuickBooks, Zapier, Make, n8n, your own code.

Examples you can build in a few minutes (none of them exists until you build it):

| Endpoint you build | What it returns or does |
|---|---|
| `appointments-for-day` | appointments for a date with client, phone, service and staff |
| `open-slots` | empty slots per staff member for a date |
| `lapsed-clients` | clients with no booking for the weeks you name |
| `no-shows` | no-shows and late cancellations with the fee status |
| `boost-clients` | Boost-charged clients for a period, with their first visit |
| `block-time` | blocks a time on a staff member's calendar (writes only after you allow it) |

Call it with your Cotlet API key, JSON in and JSON out:

```bash
curl -X POST https://cotlet.dev/api/v1/custom/appointments-for-day \
  -H "Authorization: Bearer $COTLET_API_KEY" -H "Content-Type: application/json" -d '{}'
```

Limits: one call runs up to 90 seconds, writes wait for your consent, payments are blocked. Start here: https://cotlet.dev/app/custom-api/new?app=booksy

## Connect in 2 minutes

Sign up at https://cotlet.dev, sign in to Booksy once in your Cloud Browser, then add Cotlet to your AI.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Booksy tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"booksy":{"command":"uvx","args":["booksy-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t booksy-mcp .
docker run -i --rm -e COTLET_API_KEY booksy-mcp
```

Tools: `booksy_guide`, `booksy_status`, `booksy_open`, `booksy_read`, `booksy_click`, `booksy_type`, `booksy_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install booksy-mcp        # or run it once: uvx booksy-mcp connect
booksy-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 booksy_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 booksy_agent.py status    # is Booksy ready in your Cotlet.dev account
python3 booksy_agent.py guide     # Booksy screens and sign-in link
python3 booksy_agent.py read      # open Booksy, read the page, close the browser
python3 booksy_agent.py tools     # list Cotlet.dev tools
python3 booksy_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Booksy

These are real jobs Booksy users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Booksy account.

### Calendar and open slots

#### Can ChatGPT or Claude read my Booksy calendar and tell me which slots are empty tomorrow?

Yes. With Cotlet, ChatGPT or Claude opens your signed-in Booksy calendar, lists the empty slots for each staff member tomorrow and shows the regular clients who usually book those times.

Ask your agent: "List tomorrow's empty slots in my Booksy calendar for each barber, and the regulars who usually book those times."

As an API endpoint: Yes. Save the open-slots check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get the list in Slack or email.

#### How do I stop clients booking awkward gaps in my Booksy calendar?

Partly. Booksy's help centre only covers avoiding double bookings and gaps. With Cotlet, your agent finds short gaps that cannot fit a service and adjusts your time slots. Moving a booked client needs their agreement, so that stays with you. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Find gaps in next week's Booksy calendar too short for any of my services and propose which appointments to move to close them."

#### Can an AI agent move or cancel a client appointment in Booksy and tell the client?

Yes. With Cotlet, your agent finds the client's appointment in your signed-in Booksy calendar, moves it to a free slot or cancels it, and drafts the message to the client. Nothing changes until you say yes.

Ask your agent: "Move Jay R.'s Thursday appointment in Booksy to the next free slot with Marco and draft a short message to Jay. Wait for my OK."

#### Can an AI agent answer client messages and book appointments for me in Booksy?

Yes. Booksy's AI Receptionist for calls is in early access. With Cotlet, an automation checks new client messages every 15 minutes in the cloud, replies with open slots from your Booksy calendar and books the client. Nothing is sent or booked until you say yes to the rule once. After that it runs on its own.

Ask your agent: "A client asks for a skin fade on Saturday morning. Find a free slot with Marco in Booksy, book it and draft my reply. Wait for my OK."

As an API endpoint: Yes. Save the open-slots check as an endpoint in Cotlet and call it from your own chat or voice agent in n8n or Make before it offers a time.

#### How do I sync my Booksy calendar two ways with Google Calendar so I never get double booked?

Yes. Booksy documents importing an external calendar, not two-way sync. With Cotlet, an automation runs every 15 minutes in the cloud, copies Booksy appointments into Google Calendar and your other events into Booksy as blocked time. Nothing is added until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Add next week's Booksy appointments to my Google Calendar and list any clash with events already there."

As an API endpoint: Yes. Save the appointments read as an endpoint in Cotlet and call it every morning from n8n or Make to update Google Calendar.

### Clients and rebooking

#### Can AI find Booksy clients who have not rebooked in 6 weeks and send them a message?

Yes. With Cotlet, your agent lists the clients in Booksy with no visit and nothing booked for the weeks you choose, and drafts a message for each. Booksy has Message Blasts in Marketing, and nothing is sent until you say yes.

Ask your agent: "Find Booksy clients with no visit in 6 weeks and nothing booked, and draft a short rebooking message for each."

As an API endpoint: Yes. Save the lapsed-client list as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I get my Booksy clients a confirmation message on WhatsApp every morning without typing each one?

Yes. Booksy sends its own text reminders and has a WhatsApp shortcut for one chat at a time. With Cotlet, an automation reads the day's appointments every morning in the cloud and sends each client a confirmation in WhatsApp Web. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List tomorrow's Booksy appointments with client name, phone and time, and write a confirmation message for each that I can send on WhatsApp."

As an API endpoint: Yes. Save tomorrow's appointment list as an endpoint in Cotlet and call it every evening from n8n or Make to feed your WhatsApp tool.

#### How do I send a Google review request automatically after every Booksy checkout?

Partly. Booksy has no automatic Google review request. With Cotlet, an automation lists the clients checked out each evening in the cloud and emails each one your Google link. Texts go from a phone, so Cotlet does not send those. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List today's checked-out Booksy clients and draft a short Google review request for each, with my review link."

As an API endpoint: Yes. Save today's finished appointments as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier.

#### How do I connect Booksy to my own website so clients can book from my page and from my Instagram link?

Yes. Booksy gives you a booking widget code and an Instagram Book now button. With Cotlet, your agent reads the code and link in your signed-in Booksy and pastes them into your website editor and Instagram profile. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Open the Your Website tile in my Booksy account and give me the widget code and the Instagram booking link with the steps to add them."

### No-shows, deposits and Boost

#### Can AI check my Booksy no-shows and tell me which clients I should ask for a deposit?

Yes. With Cotlet, your agent reads past appointments in your signed-in Booksy account, counts no-shows and late cancellations per client and lists who should pay a deposit.

Ask your agent: "From the last 6 months of Booksy appointments, list clients with 2 or more no-shows or late cancellations and the dates."

As an API endpoint: Yes. Save the no-show count as an endpoint in Cotlet and call it monthly from n8n, Make or a script.

#### How do I automate no-show fees and deposits in Booksy and what do I do when the charge fails?

Partly. Booksy has No-Show Protection with Deposits or Cancellation Fees and auto-charge. With Cotlet, your agent sets those options and lists failed charges and their clients every morning. Cotlet does not charge or pay, so retries stay with you. Nothing is changed until you say yes to the rule once. After that it runs on its own.

Ask your agent: "Open No-Show Protection in my Booksy settings, tell me what is switched on and list clients whose last fee or deposit did not go through."

#### Can an AI agent see which Booksy Boost clients were really mine so I can claim the refund?

Yes. Booksy lets you claim a Boost client, and the commission is refunded within 14 business days. With Cotlet, your agent lists the month's Boost clients and marks those who visited you before, so you know which to claim. Nothing is claimed until you say yes.

Ask your agent: "List this month's Booksy Boost clients and mark each who had an appointment with me before their Boost booking."

As an API endpoint: Yes. Save the Boost check as an endpoint in Cotlet and call it monthly from n8n, Make or a script.

### Reports, money and payroll

#### How do I download my Booksy reports and staff commission for payroll?

Yes. Booksy's Reports page lets you pick a period and download a report by hand. With Cotlet, your agent runs the reports for you and gives you sales, commission and tips per staff member as one sheet for payroll.

Ask your agent: "Download last week's Booksy sales per staff member with commission and tips and put them in one sheet for payroll."

As an API endpoint: Yes. Save the weekly commission read as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

#### How do I connect Booksy to QuickBooks or send my income to my accountant?

Yes. Booksy's help centre shows no accounting integration. With Cotlet, your agent reads the month's income from your Booksy reports and enters it in QuickBooks, or sends your accountant a sheet, both signed in in your Cloud Browser. Nothing is entered until you say yes.

Ask your agent: "Take last month's income from my Booksy reports and enter it in QuickBooks as sales by day. Show me the figures first."

As an API endpoint: Yes. Save the monthly income read as an endpoint in Cotlet and call it on the first of each month from n8n or Make.

#### How do I bulk change prices or services in Booksy without editing them one by one?

Yes. With Cotlet, your agent opens each service in your signed-in Booksy account and makes the same change, such as a price rise or a new duration. Nothing changes until you say yes to the list.

Ask your agent: "Raise every Booksy service price by 5 percent and round to the nearest dollar. Show me the list of old and new prices first."

### Exports and imports

#### How do I export my full Booksy client list to Excel or CSV when support says to email them?

Yes. Booksy's help centre says to email Support for a copy of the client list. With Cotlet, your agent reads the Clients pages in your signed-in Booksy account and gives you name, phone, email and last visit as a CSV.

Ask your agent: "Read all my Booksy clients and give me one CSV with name, phone, email and last visit."

As an API endpoint: Yes. Save the client read as an endpoint in Cotlet and call it weekly from n8n, Make or Zapier to keep a copy in Google Sheets.

#### How do I import my clients from another platform (CSV or Excel) into Booksy?

Yes. Booksy lets you import multiple clients from an Excel file using its template. With Cotlet, your agent can also add clients one by one from your sheet and skip those already in Booksy, so no template is needed. Nothing is added until you say yes. After that it does it all.

Ask your agent: "Add the clients in this CSV to Booksy with name, phone and email, and skip anyone already there. Show me the first five first."

#### How do I back up my Booksy appointments and client history before I switch to another app?

Yes. With Cotlet, your agent goes through your signed-in Booksy account page by page: clients, past appointments and reports. It saves each list as a file you keep, so you can switch without losing your history.

Ask your agent: "Save my Booksy clients, past appointments and last year's reports as separate CSV files before I switch apps."

#### How do I send my Booksy appointments to Google Sheets every day?

Yes. Booksy has no Zapier or Make app. With Cotlet, your agent reads the day's appointments in your signed-in Booksy account and adds them as rows to your Google Sheet. Nothing is added until you say yes.

Ask your agent: "Add today's Booksy appointments to my Google Sheet, one row each with time, client, service and barber."

As an API endpoint: Yes. Save the day's appointments read as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to fill the sheet.

## Questions from Booksy pros
**Does Booksy have an API or a Zapier app?**

Booksy's API is for partners only, and Booksy has no Zapier or Make app (checked 23 Nov 2026). With Cotlet you build your own endpoints in your signed-in Booksy Biz account and call them from Google Sheets, Zapier, Make or n8n.

**Is the Booksy app in ChatGPT for business owners?**

No. Booksy's ChatGPT app is for clients who want to book. Cotlet lets your own ChatGPT or Claude work in your Booksy Biz account for you.

**Can AI send my Booksy clients a confirmation every morning?**

Your AI lists tomorrow's appointments with phone numbers and drafts each confirmation. You send them, or your own endpoint hands them to your WhatsApp tool.

**Can AI tell me which Booksy Boost clients were really mine?**

Yes. It lists the month's Boost charges and marks the clients who visited you before, so you know which charges to dispute.

**Can AI find Booksy clients who stopped booking?**

Yes. It lists clients with no booking for the weeks you choose and drafts a message for each. Nothing goes out until you say yes.

**How do I export my Booksy client list without emailing support?**

Your AI reads your clients with phone numbers and visit history from the screens your login opens and saves them to a spreadsheet.

## Find it on

- [Booksy MCP server on Cotlet.dev](https://cotlet.dev/integrations/booksy-api-mcp-server?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=find)
- [Booksy API with Cotlet](https://cotlet.dev/integrations/api/booksy?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=find)
- [Does Booksy have an API or MCP server?](https://cotlet.dev/api-mcp-status/booksy?utm_source=github&utm_medium=readme&utm_campaign=booksy&utm_content=find)
- [PyPI package booksy-mcp](https://pypi.org/project/booksy-mcp/)

## More barber and beauty apps on Cotlet

- [Squire MCP](https://github.com/cotlet-connect/squire-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [StyleSeat MCP](https://github.com/cotlet-connect/styleseat-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Salonized MCP](https://github.com/cotlet-connect/salonized-mcp)
