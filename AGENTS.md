# Eidos Travel Hub — Agent Orientation

You are an agent working in the Eidos Travel Hub repository.

## What this repo is

A collection of agent skills for travel hacking — maximizing the value of points, miles, and credit card benefits. Skills are contracts and playbooks that an agent can execute given user inputs (points balances, trip details, airport, card inventory).

## Skills in this hub

| Skill | What it does |
|-------|-------------|
| `bonus-radar` | Tracks current credit card sign-up bonuses vs historical highs. Fetches live from Doctor of Credit. Returns apply/wait/skip per card. |
| `points-optimizer` | Given a trip and points balances, ranks all award options with transfer paths and CPP. |
| `transfer-partner-map` | Maps transfer partners for any currency — ratios, transfer times, gems vs traps. |
| `credit-card-stack` | Designs an optimal card stack for a spend profile with annual fee math. |
| `lounge-access` | Finds every lounge accessible at an airport given cards and status. |
| `booking-process` | End-to-end award booking: search → validate → transfer → book → confirm. |
| `award-booking-playbook` | Strategy for finding award space — timing, tools, hidden availability. |
| `improve-travel-hub` | Propose improvements to this hub. |
| `doctor-travel-hub` | Audit this hub for stale data and structural problems. |

## Key rules for this domain

- **Never recommend transferring points until award space is confirmed.** Transfers are one-way.
- **bonus-radar requires a live fetch** from Doctor of Credit before scoring — historical highs in the skill are baselines, not current offers.
- **CPP estimates are estimates** — dynamic pricing programs (Delta SkyMiles) may differ significantly.
- **Phone bookings are real** — some routes require calling the airline, not booking online. Always flag this.
- **Fuel surcharges are a trap** — BA Avios on BA metal, some partner bookings. Always warn.

## Eidos ecosystem

This hub is discoverable via `npx skills add eidos-agi/eidos-travel-hub` and searchable through eidos-skills-hub MCP server.
