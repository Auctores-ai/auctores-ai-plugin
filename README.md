# Auctores for Claude

[Auctores](https://www.auctores.ai) is hotel software, made in the EU, that predicts which bookings are likely to cancel or not show up, and how many rooms will actually be occupied. On that basis it suggests extra rooms to sell (Smart Overbooking), reports the room revenue recovered that way, and shows where cancellations come from (Cancellation Intelligence).

This plugin connects Claude to your Auctores account, read-only, and adds workflows for the revenue meeting, Smart Overbooking suggestions and why availability changed, recovered revenue, bookings likely to cancel or not show up, and Cancellation Intelligence. Claude can use the same data, in chats and scheduled tasks, to plan front office and housekeeping staff, guest messages and marketing on the guests likely to arrive.

## Getting started

1. **Add the plugin.**
   - Claude (web and desktop app): open **Customize > Plugins**, select **Discover**, find **Auctores** and select **Add**. Directory plugins are available on Pro, Max, Team and Enterprise plans.
   - Claude Code (2.1.275 or later):

     ```
     /plugin install auctores --marketplace Auctores-ai/auctores-ai-plugin
     ```

2. **Connect Auctores.** The plugin needs this step before it can show anything.
   - Claude (web, desktop, Cowork): **Customize > Connectors**, select **Auctores**, then **Connect** (or open the plugin and its **Connectors** tab).
   - Claude Code: run `/mcp`, select `auctores`, then **Authenticate**.
   - New to Auctores? Create your account in that same sign-in. The mobile app uses the connection you made on the web or desktop.
3. **Connect your PMS in Auctores.** After you approve Auctores, the app opens the PMS step. Pick your PMS and connect it yourself, or book a short support call and we set it up together. Is your PMS not listed? Tell us which one you use; we are happy to look into adding it.
4. **Ask Claude**, for example "Brief me on the next two weeks for my hotel." Not sure where you stand? Ask "Help me set up Auctores."

## What this plugin contains

- **Auctores connector**: the remote MCP server at `https://mcp.auctores.ai/mcp` (22 read-only tools).
- **Six skills:**
  - `get-started`: what Auctores is, how to connect it and your PMS, and how to reach us.
  - `hotel-briefing`: the coming weeks for your revenue meeting: expected occupancy, Smart Overbooking suggestions, data freshness and prediction accuracy.
  - `reservation-risk-review`: bookings most likely to cancel or not show up.
  - `cancellation-analysis`: Cancellation Intelligence patterns by channel, room type, stay profile, season and timing.
  - `recovery-report`: recovered revenue for a period, with the bookings behind it.
  - `availability-explanation`: why extra availability changed, using your strategy, date-range overrides and recorded PMS updates.

## What it connects to and sends

- The plugin talks only to the Auctores MCP server at `https://mcp.auctores.ai/mcp`.
- You sign in with your Auctores account. Sign-in uses Auctores' OAuth server (Supabase Auth) and the consent page at `app.auctores.ai`.
- Claude sends the parameters of your question (hotel, date range, filters) to the MCP server. The server returns only data your Auctores account already sees in the app: expected occupancy, Smart Overbooking suggestions, reservation IDs, stay dates, room types, risk scores, cancellation statistics and recovered revenue. No guest names, email addresses or phone numbers.
- Everything is read-only. The plugin cannot change your availability, strategy, Auto Apply setting or anything in your PMS. It runs no local code and stores nothing.

## Requirements

An Auctores account (you can create it when you connect) and your hotel's PMS connected in Auctores.

## Example prompts

- Help me set up Auctores.
- Brief me on the next two weeks for my hotel.
- Which bookings arriving next week are most likely to cancel or not show up?
- Which booking channels have the highest cancellation and no-show rates, and how close to arrival do guests cancel?
- How much revenue did Auctores recover for us last month, and which bookings are behind it?
- Why is no extra availability suggested on some dates in the next two weeks?
- How many extra rooms does Smart Overbooking suggest for next weekend?
- Show expected occupancy for each day of the week after next, so we can plan staff and housekeeping.
- Draft a short, friendly pre-arrival message for the bookings arriving in the next three weeks that are likely to cancel.
- How many rooms do we expect to actually be occupied next Saturday?

## Help and support

We are happy to help with the setup or any question:

- Email: info@auctores.ai
- Contact page: https://www.auctores.ai/contact
- Short support call: https://calendly.com/valentin-auctores/30min

Privacy policy: https://app.auctores.ai/overbooking/privacy

## License

Copyright (c) 2026 Auctores Technologies OÜ. All rights reserved. See [LICENSE](LICENSE).
