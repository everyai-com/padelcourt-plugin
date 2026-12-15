---
name: padelcourt
description: Plan padel sessions with PadelCourt's tools (find courts, quote session, membership break-even, build booking request, match reminders, week plan). Use when someone asks for help with any of these.
---

# PadelCourt

The plugin connects the `padelcourt` MCP server. Pick the tool that matches the question:

- **Find courts** (`find_courts`): Filter padel clubs the user provides by indoor-only, max hourly price and minimum rating, then rank the rest by a score (50% rating, 30% price, 20% travel time) and name the top pick.
- **Quote session** (`quote_session`): Price one padel court booking: hourly rate x duration (0.5-2 h) plus an optional $15 ball machine, and split the total per player (2-8, default 4).
- **Membership break-even** (`membership_break_even`): Compare a monthly padel club membership with pay-as-you-go: sessions per month needed to break even, what the user would pay each way at their own session count, and which option wins.
- **Build booking request** (`build_booking_request`): Draft a court booking-request message the user can send to a padel club for a date, time and number of players.
- **Match reminders** (`match_reminders`): Compute reminder times (UTC ISO datetimes) a set number of hours before a padel match, default 24h and 2h before.
- **Week plan** (`week_plan`): Fit as many candidate padel sessions as possible into a weekly budget, taking the cheapest first; returns the chosen sessions, total spent and money left.

## How to answer
- Lead with the tool's answer, then the figures that matter.
- Prices and times are estimates; say so, and never invent a figure a tool did not return.
- Nothing is booked, sent or paid on anyone's behalf; drafts are for the person to send.
