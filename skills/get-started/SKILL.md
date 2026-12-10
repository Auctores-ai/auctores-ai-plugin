---
name: get-started
description: "Help someone start using Auctores in Claude: what Auctores is, how to connect the Auctores connector (a new hotel creates its Auctores account in that sign-in), how to connect the hotel's PMS, and how to reach Auctores for help by email, contact page or a support call. Use when the user asks what Auctores is or does, how to set it up or sign up, why Auctores tools are missing, not connected or show no hotel, or when another Auctores skill cannot reach the user's hotel data."
---

# Get started with Auctores

Help the user get from "plugin added" to "my hotel's data in Claude". Keep it short and practical, and answer what they asked first.

## What Auctores is

Auctores is hotel software, made in the EU, for the team running the hotel. It predicts which bookings are likely to cancel or not show up, and how many rooms will actually be occupied. On that basis it offers:

- Smart Overbooking suggestions: how many extra rooms to sell on dates where cancellations are expected, within the hotel's limits; the Auctores app can update availability in the PMS when Auto Apply is on;
- a report of the room revenue recovered that way;
- Cancellation Intelligence: where cancellations and no-shows come from (channel, room type, stay profile, lead time).

This plugin reads that data from the user's Auctores account. It is read-only: it cannot change availability, settings or anything in the PMS.

## What the plugin needs

1. **The Auctores connector, connected in Claude.** The user signs in with an Auctores account. A hotel without an account creates one in that same sign-in.
2. **The hotel's PMS, connected in the Auctores app**, so Auctores can read the hotel's bookings. After a new account approves Auctores, the app opens this step in a new tab. Which PMS are supported comes from Auctores itself (see below); do not name or guess PMS from memory.

## Check where the user stands

**Auctores tools are available:** call `get_current_user` and read `setup`.

- `hotel_ready: true`: setup is done. Answer the user's question with the other Auctores skills.
- `pms_connected: true`, `hotel_ready: false`: one step left: setting up the first hotel in Auctores, on the connect page that `setup` gives.
- `pms_connected: false`: the user can connect the PMS themselves on the connect page that `setup` gives. Name the PMS in `setup.supported_pms`. If theirs is in `setup.coming_soon_pms`, say it is already on the list.
- `setup` without `pms_connected`, or no `setup`: show the `next_step` text if a result has one, otherwise the connect page from `setup`.

**Auctores tools are not available** (the connector is not connected, sign-in did not finish, or calls fail with an authentication error): tell the user how to connect in the app they use, then ask them to try again.

- Claude on the web or the desktop app, and Cowork: Customize > Connectors, select Auctores, then Connect (or open the Auctores plugin and its Connectors tab). Sign in, or create an Auctores account, and approve.
- Claude Code: open the list of MCP servers, select auctores, then Authenticate. The sign-in opens in the browser.
- Claude mobile app: connect once on the web or the desktop app; the connection then works on mobile too.

Never ask the user to paste sign-in details into the chat, and never claim Auctores is connected when the tools are not available.

## Help from Auctores

Auctores is happy to help anyone with the setup or with questions, by email, through its contact page or in a short support call.

- When the Auctores connector is connected, give those details exactly as it returns them: the support-call page in `setup`, the `contact` details in a no-hotel answer, and the support details in the connector's instructions. Never guess or invent them.
- Before it is connected, those details arrive once it is. Until then, point the user to the Auctores plugin page in the Claude directory, which lists the Auctores homepage and help page.

If the user's PMS is not supported yet, tell them Auctores is happy to look into adding it for them, and that they can share a few details about their setup by email or in a support call.

Mention help when it fits the conversation: the user is stuck, asks how to set up, asks for a demo or sample data, or uses a PMS that is not listed. Do not repeat it in every answer, do not push, and do not mention prices, revenue promises or time estimates.
