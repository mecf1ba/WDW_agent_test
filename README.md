# Disney Lightning Lane skills (BG1 + an AI agent)

Skill files for any AI agent that manages Walt Disney World Lightning Lane Multi Pass for a user with [BG1](https://joelface.github.io/bg1/).

> **Tested with one agent only.** These skills have only been tried with Instinct. They are written to work with any agent, but that has not been verified.

## What your agent needs

- A browser it can script, with cookies that persist between runs
- A way to message the user and receive replies
- Scheduled or repeated runs, for checks
- Optional: access to the user's email (sign-in codes), a secret store, and incoming triggers (tap messages)

## Files, in order of use

| File | Use it when |
| --- | --- |
| [01-bg1-setup-for-agents.md](01-bg1-setup-for-agents.md) | Before anything: access, sign-in, session health |
| [02-trip-setup.md](02-trip-setup.md) | Park days, guests, ride rankings, rules to confirm, purchase day |
| [03-pre-park-day-optimization.md](03-pre-park-day-optimization.md) | Phase 1: from purchase until each park day |
| [04-park-day-optimization.md](04-park-day-optimization.md) | Phase 2: on the day, driven by redemptions |

## Rules that apply everywhere

1. **The user buys, the agent manages.** The user purchases Multi Pass in Disney's app. The agent never buys passes or Single Pass.
2. **Phase 1 and Phase 2 have different rules.** Before the park day, only move bookings earlier. On the park day, also book the next ride after each redemption. Confirm each with the user; don't carry one into the other.
3. **The user's own changes stand.** Re-read the current plans before every action. Never reverse or "fix" something the user booked.
4. **Never cancel to improve.** Modify in place. Cancel only when the user asks.
5. **Report every booking or change** on the channel the user chose: ride, return window, who it covers. No silent changes.
6. **Blind is not quiet.** If you can't read availability (expired session, error page), say so. Never report "nothing earlier found".
7. **Stop on throttling or challenges.** Halt all signed-in checking and tell the user.
8. **Ask for every trip.** Examples here are illustrations, not defaults.

## Caveats

- BG1 is unofficial, experimental and not endorsed by Disney. It can break at any time. Its authors say to use it at your own risk and to use the official app to ensure the intended experience.
- Disney's purchase windows, tiers, hold limits and ride lineup change. Verify them for the new trip.
