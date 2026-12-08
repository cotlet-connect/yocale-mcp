# Yocale API integration and MCP server: connect Yocale to ChatGPT, Claude and any AI agent

**Yocale API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Yocale account.** Yocale has no official MCP server and no ChatGPT or Claude app, and we found no public API documentation or key page (checked 28 Nov 2026). Cotlet.dev connects your own signed-in Yocale account to any AI agent, so you ask in plain words and the AI helps you check tomorrow's appointments, chase unfilled forms, list booking question answers, find duplicate clients and packages running out.

## What you can ask

> List tomorrow's appointments with client, service, staff and whether the client confirmed. Flag overlaps and double bookings.

> Which clients with an appointment in the next 3 days have not completed their intake form or consent? Draft a reminder for each. Send after my OK.

> For bookings in the next 60 days, list the answers to my custom booking questions (event date, location, number of people) in one table.

> Find clients that look like duplicates (same phone or email, different spelling) and propose which to merge. Merge nothing yet.

> List invoices still unpaid and clients who no-showed or cancelled late in the last 30 days, with the amount, and draft a message for each.

## What owners of salons, spas and makeup studios, bridal artists included, who run bookings in Yocale ask their AI to do in Yocale

From owners of salons, spas and makeup studios, bridal artists included, who run bookings in Yocale' posts on Reddit, forums, review sites and the Yocale help center (checked 28 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Tomorrow's appointments and who is unconfirmed | "List tomorrow's appointments with client, service, staff and whether the client confirmed. Flag overlaps and double bookings." | Daily |
| Forms not filled before the appointment | "Which clients with an appointment in the next 3 days have not completed their intake form or consent? Draft a reminder for each. Send after my OK." | Daily |
| Wedding date and trial answers from booking questions | "For bookings in the next 60 days, list the answers to my custom booking questions (event date, location, number of people) in one table." | Your own endpoint, called from a sheet or n8n |
| Duplicate and messy clients | "Find clients that look like duplicates (same phone or email, different spelling) and propose which to merge. Merge nothing yet." | When you ask |
| Unpaid invoices, deposits and no-shows | "List invoices still unpaid and clients who no-showed or cancelled late in the last 30 days, with the amount, and draft a message for each." | Weekly |
| Packages and memberships running out | "Which clients have a package with 1 session left or a membership renewing in the next 7 days? Draft a short offer for each." | Weekly |
| Weekly numbers per staff member | "Give me last week's revenue, number of appointments and no-shows per staff member and service, compared with the week before." | Weekly |
| Clients who have not come back | "List clients whose last visit was more than 60 days ago and who have no future appointment. Draft a comeback message." | Monthly |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Yocale API

Yocale has no public API documentation or API key page that we could find, which is unconfirmed and not proof that there is no API (checked 28 Nov 2026). With Cotlet.dev you build your own Yocale API: show your AI agent a job once in your signed-in Yocale account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/yocale

Endpoints you can build in a few minutes (none of them exists until you build it):

- `tomorrow-appointments`: Tomorrow's appointments with client, service, staff and confirmation
- `booking-question-answers`: The answers to your custom booking questions for bookings in the next 60 days
- `expiring-packages`: Clients with a package almost used up or a membership renewing soon
- `forms-not-filled`: Clients with an appointment soon and an intake form or consent still open
- `lapsed-clients`: Clients with no visit for N days and no future appointment
- `reminder-drafts`: Prepare a reminder for one client after your OK

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/tomorrow-appointments`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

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

This repo is a real MCP server. It speaks MCP over stdio, lists its Yocale tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"yocale":{"command":"uvx","args":["yocale-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t yocale-mcp .
docker run -i --rm -e COTLET_API_KEY yocale-mcp
```

Tools: `yocale_guide`, `yocale_status`, `yocale_open`, `yocale_read`, `yocale_click`, `yocale_type`, `yocale_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install yocale-mcp        # or run it once: uvx yocale-mcp connect
yocale-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 yocale_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 yocale_agent.py status    # is Yocale ready in your Cotlet.dev account
python3 yocale_agent.py guide     # Yocale screens and sign-in link
python3 yocale_agent.py read      # open Yocale, read the page, close the browser
python3 yocale_agent.py tools     # list Cotlet.dev tools
python3 yocale_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Yocale

These are real jobs Yocale users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Yocale account.

### Daily calendar checks

#### Can ChatGPT or Claude handle tomorrow's appointments and who is unconfirmed in Yocale for me?

Yes. With Cotlet, ChatGPT or Claude reads tomorrow's calendar in your signed-in Yocale account and lists each appointment with the client, service, staff and whether the client confirmed. It flags overlaps and double bookings. Nothing changes in Yocale.

Ask your agent: "List tomorrow's appointments in Yocale with client, service, staff and whether the client confirmed. Flag overlaps and double bookings."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every evening from n8n, Make or Zapier to get tomorrow's list.

#### Can ChatGPT or Claude handle forms not filled before the appointment in Yocale for me?

Yes. Yocale has intake and consent forms and automated reminders. With Cotlet, your agent lists the clients with an appointment in the next 3 days whose form is still open and drafts a reminder for each. Nothing is sent until you say yes.

Ask your agent: "Which clients with an appointment in the next 3 days in Yocale have not completed their intake form or consent? Draft a reminder for each."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every morning from n8n, Make or Zapier to get the clients to remind.

#### Can ChatGPT or Claude handle wedding date and trial answers from booking questions in Yocale for me?

Yes. Yocale's online booking widget can ask custom questions. With Cotlet, your agent reads the answers for bookings in the next 60 days, such as event date, location and number of people, and puts them in one table. Nothing changes in Yocale.

Ask your agent: "For Yocale bookings in the next 60 days, list the answers to my custom booking questions (event date, location, number of people) in one table."

As an API endpoint: Yes. Save the table as an endpoint in Cotlet that returns the answers as JSON, and call it from n8n, Make or a script to fill a sheet.

### Clients and payments

#### Can ChatGPT or Claude handle duplicate and messy clients in Yocale for me?

Yes. Yocale can merge duplicate clients. With Cotlet, your agent scans the client list for the same phone or email with different spelling and proposes which records to merge. Nothing is merged until you say yes.

Ask your agent: "Find Yocale clients that look like duplicates (same phone or email, different spelling) and propose which to merge. Merge nothing yet."

#### Can ChatGPT or Claude handle unpaid invoices, deposits and no-shows in Yocale for me?

Yes. Yocale has automated invoicing and flows on its own. With Cotlet, an automation checks every day in the cloud for unpaid invoices and late cancellations or no-shows from the last 30 days, with the amount, and sends each client a message. Nothing is sent until you say yes to the rule once. After that it runs on its own.

Ask your agent: "List Yocale invoices still unpaid and clients who no-showed or cancelled late in the last 30 days, with the amount, and draft a message for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to see who owes money.

#### Can ChatGPT or Claude handle packages and memberships running out in Yocale for me?

Yes. With Cotlet, your agent reads the packages and memberships of your clients in Yocale and lists those with 1 session left or a membership renewing in the next 7 days, then drafts a short offer for each. Nothing is sent until you say yes.

Ask your agent: "Which Yocale clients have a package with 1 session left or a membership renewing in the next 7 days? Draft a short offer for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to see packages running out.

#### Can ChatGPT or Claude handle clients who have not come back in Yocale for me?

Yes. Yocale has automated reminders and client filters. With Cotlet, your agent lists clients whose last visit was more than 60 days ago and who have no future appointment, then drafts a comeback message for each. Nothing is sent until you say yes.

Ask your agent: "List Yocale clients whose last visit was more than 60 days ago and who have no future appointment. Draft a comeback message for each."

As an API endpoint: Yes. Save the list as an endpoint in Cotlet and call it every month from n8n, Make or Zapier to find clients to win back.

### Reports

#### Can ChatGPT or Claude handle weekly numbers per staff member in Yocale for me?

Yes. Yocale has a dashboard and reports. With Cotlet, your agent reads last week's revenue, appointments and no-shows per staff member and service and compares them with the week before. Nothing changes in Yocale.

Ask your agent: "Give me last week's revenue, number of appointments and no-shows per staff member and service in Yocale, compared with the week before."

As an API endpoint: Yes. Save the weekly numbers as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier.

## Questions from Yocale users

**Does Yocale have an API?**

Yocale has no public API documentation or API key page that we could find, which is unconfirmed and not proof that there is no API (checked 28 Nov 2026). With Cotlet.dev you build your own Yocale API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/yocale

**How do I connect Yocale to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Yocale once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Yocale API key.

**Is there a way to use Claude with Yocale?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Yocale account.

**Is there a Yocale MCP server?**

Yocale has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Yocale account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Yocale have an API or MCP server I can use for my business?**

Yocale has no official MCP server, and we found no public API documentation (checked 28 Nov 2026). Cotlet.dev works in your Yocale account in a browser, with no key.

**Can ChatGPT or Claude read my Yocale calendar and clients?**

Yes, through your own signed-in session in Cotlet.dev. Messages and merges wait for your approval.

## Find it on

- [Yocale on Cotlet.dev](https://cotlet.dev/integrations/mcp/yocale?utm_source=github&utm_medium=readme&utm_campaign=yocale&utm_content=find)
- [PyPI package yocale-mcp](https://pypi.org/project/yocale-mcp/)
- [Odel](https://odel.app/modules/cotlet/yocale)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/yocale/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Identifix MCP](https://github.com/cotlet-connect/identifix-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [HotSchedules MCP](https://github.com/cotlet-connect/hotschedules-mcp)
- [Homebase MCP](https://github.com/cotlet-connect/homebase-mcp)
- [Sling MCP](https://github.com/cotlet-connect/sling-mcp)
- [Tanda MCP](https://github.com/cotlet-connect/tanda-mcp)
- [Rotaready MCP](https://github.com/cotlet-connect/rotaready-mcp)
- [Clover MCP](https://github.com/cotlet-connect/clover-mcp)
- [Epos Now MCP](https://github.com/cotlet-connect/eposnow-mcp)
- [SpotOn MCP](https://github.com/cotlet-connect/spoton-mcp)
- [Olo MCP](https://github.com/cotlet-connect/olo-mcp)
- [SevenRooms MCP](https://github.com/cotlet-connect/sevenrooms-mcp)
- [MaidCentral MCP](https://github.com/cotlet-connect/maidcentral-mcp)
- [Launch27 MCP](https://github.com/cotlet-connect/launch27-mcp)
- [WinTeam MCP](https://github.com/cotlet-connect/winteam-mcp)
- [CleanTelligent MCP](https://github.com/cotlet-connect/cleantelligent-mcp)
- [Clean Smarts MCP](https://github.com/cotlet-connect/cleansmarts-mcp)
- [CleanerPlanner MCP](https://github.com/cotlet-connect/cleanerplanner-mcp)
- [Squeegee MCP](https://github.com/cotlet-connect/squeegee-mcp)
- [MoeGo MCP](https://github.com/cotlet-connect/moego-mcp)
- [Gingr MCP](https://github.com/cotlet-connect/gingr-mcp)
- [PawFinity MCP](https://github.com/cotlet-connect/pawfinity-mcp)
- [Groomer.io MCP](https://github.com/cotlet-connect/groomerio-mcp)
- [PetExec MCP](https://github.com/cotlet-connect/petexec-mcp)
- [Revelation Pets MCP](https://github.com/cotlet-connect/revelationpets-mcp)
- [Kennel Connection MCP](https://github.com/cotlet-connect/kennelconnection-mcp)
- [ProPet MCP](https://github.com/cotlet-connect/propet-mcp)
- [PetLinx MCP](https://github.com/cotlet-connect/petlinx-mcp)
- [Taplink MCP](https://github.com/cotlet-connect/taplink-mcp)
- [Ko-fi MCP](https://github.com/cotlet-connect/kofi-mcp)
- [Paperbell MCP](https://github.com/cotlet-connect/paperbell-mcp)
- [CoachAccountable MCP](https://github.com/cotlet-connect/coachaccountable-mcp)
- [Kartra MCP](https://github.com/cotlet-connect/kartra-mcp)
- [WebinarJam MCP](https://github.com/cotlet-connect/webinarjam-mcp)
- [Crowdcast MCP](https://github.com/cotlet-connect/crowdcast-mcp)
- [Maven MCP](https://github.com/cotlet-connect/maven-mcp)
- [Heartbeat MCP](https://github.com/cotlet-connect/heartbeat-mcp)
- [Demio MCP](https://github.com/cotlet-connect/demio-mcp)
- [Zenfolio MCP](https://github.com/cotlet-connect/zenfolio-mcp)
- [Lightfolio MCP](https://github.com/cotlet-connect/lightfolio-mcp)
- [GotPhoto MCP](https://github.com/cotlet-connect/gotphoto-mcp)
- [Client Diary MCP](https://github.com/cotlet-connect/clientdiary-mcp)
- [ShootQ MCP](https://github.com/cotlet-connect/shootq-mcp)
- [Session MCP](https://github.com/cotlet-connect/usesession-mcp)
- [Simple Booth MCP](https://github.com/cotlet-connect/simplebooth-mcp)
- [Aisle Planner MCP](https://github.com/cotlet-connect/aisleplanner-mcp)
- [Floranext MCP](https://github.com/cotlet-connect/floranext-mcp)
- [DJ Intelligence MCP](https://github.com/cotlet-connect/djintelligence-mcp)
- [TimeTap MCP](https://github.com/cotlet-connect/timetap-mcp)
- [Tattoodo Books MCP](https://github.com/cotlet-connect/tattoodo-mcp)
- [Ovatu MCP](https://github.com/cotlet-connect/ovatu-mcp)
- [SalonUltimate MCP](https://github.com/cotlet-connect/salonultimate-mcp)
- [SalonIQ MCP](https://github.com/cotlet-connect/saloniq-mcp)
- [Noterro MCP](https://github.com/cotlet-connect/noterro-mcp)
- [SimpleSpa MCP](https://github.com/cotlet-connect/simplespa-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/yocale?utm_source=github&utm_medium=readme&utm_campaign=yocale

Start free: https://cotlet.dev/signup?app=yocale&utm_source=github&utm_medium=readme&utm_campaign=yocale
