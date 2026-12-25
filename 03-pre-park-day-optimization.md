---
name: lightning-lane-pre-park-day
description: Phase 1. After Multi Pass is bought and before each park day, move held Lightning Lanes to earlier times. Use for scheduled availability checks.
---

# Phase 1: before the park day

## The rule

**Keep the same attraction. Only move it earlier.** Modify an existing Lightning Lane only if there's an earlier time, and don't swap attractions. Confirm this is what the user wants.

- No swaps, even to a higher-ranked ride that opens up.
- No new bookings.
- Never cancel. Canceling releases the slot with no promise of another.
- Ignore overlaps with other Lightning Lane windows and dining, **if the user said so**. Disney will warn you; accept the warning.

The user may change this rule at any point, often right after buying. Use their latest instruction.

## Exceptions

Only ones the user names, exactly as scoped. Example: "if a slot for Ride X before 9am appears, swap Ride Y for it." That covers that swap, that park, that cutoff, and nothing else.

## Each check

1. Confirm BG1 is loaded and signed in.
2. Read `Plans`. The user may have changed times or bookings since last time. That is now the baseline.
3. For each held ride, look for an earlier time.
4. If there is one, modify, confirm the guests are unchanged, then re-read `Plans`.
5. Report: ride, old time, new time, guests. If nothing changed, stay quiet.

## Cadence

- Default: hourly, at a random minute within the hour.
- BG1 shows expected drop times. If the user agreed to extra checks, also look at each drop and one minute after.
- Stop all checks if Disney throttles or challenges the account, and tell the user.

## What to expect

- Gains can be large. A ride can move several hours earlier, sometimes in more than one step, the day before.
- Many slots vanish before the modify screen opens. Back out keeping the current booking and try at the next check.
