---
name: recovery-report
description: Report the room revenue Auctores recovered for a hotel and the bookings behind it, keeping realised revenue, future bookings and cancellations apart. Use for recovery reviews and booking reconciliation; not total hotel revenue, invoices or prediction accuracy. Needs the Auctores connector; if it is not connected, give the connect steps and the support options.
---

# Recovery report

**Not connected yet?** If the Auctores tools are not available, sign-in did not finish, or a result says no hotel is set up, do not stop at "not connected". Tell the user what is needed and how: connect Auctores (Claude web, desktop or Cowork: Customize > Connectors > Auctores > Connect; Claude Code: open the list of MCP servers, select auctores, then Authenticate), create an Auctores account in that same sign-in if they have none, then connect their PMS in the Auctores app. If a result has `next_step`, show that instead: it says what is left for this account. Auctores is happy to help with the setup by email, its contact page or a short support call; give those details as the connector returns them, and see the Auctores get-started skill for what to say before it is connected.

Read [common guidance](references/common.md) and [impact and detail contract](references/recovery-contract.md). Preserve the user's meaning of “this month”: arrival/stay cohort, booking creation, or another explicitly supported date basis.

## Retrieve and reconcile

- Use `get_impact_report` for source-reported impact: `timeframe: all_time\|weekly\|monthly`, optional `date_reference` and bounded `limit`. A calendar date is not a date-reference selector. For a month request, use monthly rows on one basis and select the requested bucket locally.
- If the user's basis is ambiguous, use a clearly stated arrival-cohort assumption for a routine overview; ask when it would materially change an accounting/reconciliation answer. “Bookings made” means booking basis. Discover actual basis values from returned rows if not known.
- Use the server's `groups` for each date basis and currency. Combined `metrics`/`chart` are null/empty when the response has multiple groups; this is not zero recovery. Choose the requested group and period, retaining `data_quality` warnings. Do not add groups from different date bases or currencies.
- Impact has no `date_from`, `date_to` or `offset`. If a filled limit prevents reaching a requested old period, increase the limit within its 1000 maximum only as needed; at the cap, state incomplete coverage. Missing period rows are unavailable, not zero recovery. Do not substitute lifetime values for this month.
- For booking evidence/export questions, use `get_recovery_reservations` with explicit dates, `date_reference`, optional `checked_in` or exact `reservation_id`, `limit` and `offset`. Follow every page for requested full totals. The detail response's `date_reference` values differ from impact's.
- Summarize detail by original currency and checked-in flag without converting currencies or inferring cancelled or future-booking status from false. Gross booking amounts and impact aggregates can differ in period, population, outcome definition or source refresh; test those explanations before comparing totals.

## What can be claimed

Call it recovered revenue: the gross revenue of bookings accepted when the room type was already full, as recorded in the PMS. Use “realised” for the checked-in part the source reports as realised. Do not call it cash received, profit or an invoice amount, and do not derive fees/invoices from marketing pricing. If the user asks whether these bookings are proven extra revenue, explain what the figure measures.

Separate reported realised, cancelled and confirmed/future-booking values where the source actually supplies them. Detail supplies only gross and checked-in state; it cannot reconstruct all three groups. A quality or refresh limitation remains visible even when a figure is nonzero.

Use the server's `realization_rate`: checked-in / (checked-in + cancelled), excluding pending bookings. It is null with no settled bookings. `checked_in_share_of_total` is a different measure that includes pending bookings in its denominator. Label the measure and preserve the returned definition.

## Answer

State property, exact period/date basis, currency and refresh information available for that source. Lead with source-reported recovery for that scope; show booking evidence separately and label previews. Explain any mismatch without forcing the two sources to reconcile or claiming that accuracy validates revenue.
