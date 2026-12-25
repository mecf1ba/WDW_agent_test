---
name: lightning-lane-park-day
description: Phase 2. On a park day, detect redemptions, book the next ranked ride, keep moving bookings earlier, and log the day. Use from before park open until no slots remain.
---

# Phase 2: park day

The user should not have to follow a guide. You watch, book and tell them. Confirm the party, ranking and cadence for **this** park before the day starts.

## Before open

- Sign in fresh and confirm BG1 shows data.
- Read `Plans` and note the starting bookings.
- Open the day's log.

## Redemption triggers

In order of reliability:

1. The user says they used one.
2. A pass disappears from `Plans` (and its absence isn't explained by a cancel or change).
3. An automated message from the user's phone when they tap (setup below).

A tap message is an imperfect trigger. It means "check now", **never** "a Lightning Lane was redeemed":

- Entering a park is also a tap.
- Some Lightning Lane redemptions take two taps, so you may get two messages for one ride.
- The message doesn't say which ride was used, so it's easy to assume the wrong one.

Verify in `Plans` before booking. If `Plans` doesn't show the change yet, ask the user which ride they tapped in for, and check again shortly.

## Set up the tap automation (iPhone)

The point is to act right after a redemption without the user having to remember to tell you. The user does this once on their phone.

Before you start: the user's Disney MagicMobile pass is in Apple Wallet, and your agent has a number or channel that can receive an iPhone message.

1. Open the **Shortcuts** app and create a new personal automation.
2. Choose the Wallet trigger (some iOS versions call it **Transaction**), for when a pass is tapped.
3. Select the **Disney MagicMobile** pass. The automation reads: "When Disney MagicMobile Pass is tapped".
4. Set it to run without asking (**Run Immediately**), so the user doesn't have to approve each one.
5. Add the **Send Message** action.
   - Message: `Disney card was tapped, check lightning lane availability`
   - Recipient: your agent's message channel
6. Save it with a clear name.

Test it before the trip:

- Run the shortcut by hand and confirm the message reaches the agent. This tests sending only.
- Test the trigger itself with a real tap of the pass as early as you can, such as at park entry, and confirm a message arrives.
- Set up and test on the device the user will tap with.
- If no message arrives on the day, rely on the user telling you and on your scheduled `Plans` checks.

Menu names can differ between iOS versions. See Apple's guide to [Shortcuts automations](https://support.apple.com/guide/shortcuts/add-automations-apdfbdbd7123/ios). Other phones need their own equivalent.

## After each redemption

1. Read `Plans`.
2. Go down the park's ranking. Skip rides already held or already redeemed.
3. Take the first ride with a bookable slot, earliest time, for the whole party.
4. If it has no slot or is blocked for that ride, go to the next one.
5. Confirm guests and window, book, re-read `Plans`, report and log.

Between redemptions, keep trying to move held bookings earlier (same ride).

**If the user changes a booking, keep their version.** Don't switch it back.

## Keep the party together

- If only some guests are eligible, don't book a partial party on your own. Ask. They may prefer to wait, or to drop one guest's extra pass so everyone can book the next ride together. Cancel only if they ask.
- Limits apply **per guest**, and guests free up at different times. A full-party booking can take several tries a few minutes apart.
- If Disney won't add someone to a booking the user made (`Modify Party` lists only the user), leave that booking alone and book the other guest separately at a time close to it, when the user wants that.

## Blocks you will see

| Message | Likely meaning | Do |
| --- | --- | --- |
| Redemption needed | A held pass still counts; Disney may not have registered the tap | Retry every 2 to 3 minutes |
| Tier limit reached | The guest already holds a pass of that tier (up to the hold limit) | Retry after registration, or go down the ranking |
| Experience limit reached | The guest has already had or holds that attraction | Skip it |
| Not enough slots for the party | Partial availability | Retry, or ask the user |
| Network request failed, repeatedly | Possibly throttling | Stop checking and tell the user |

Expect a limit of 3 unredeemed passes per guest (verify the current rule). Also:

- **Registration lag.** The next slot can stay blocked for minutes after a tap. A retry about a minute later can succeed.
- **Unused passes block too.** A pass nobody rides can stop new bookings. Tell the user; don't cancel it yourself.
- **Multiple Experiences pass.** When a ride goes down, its booking may turn into a pass usable at other rides. It can count against the tier limit. Tell the user where it works and don't spend it without their say.
- **Slots flash.** Popular ones can disappear in under 30 seconds. Don't promise them. Checks every 12 minutes miss them.
- **The user's app may work when you don't.** If your session keeps failing, say so right away so they can book it.

## Polling cadence and risk

Frequent automated checks on the user's signed-in account **can get it flagged, restricted or banned**. Explain this and get explicit agreement before going faster than hourly.

| Option | Upside | Downside |
| --- | --- | --- |
| Hourly plus on each tap | Lower account risk | Misses most short-lived slots |
| About every 12 minutes plus on each tap | More chances to catch drops | More risk; still misses flash slots |

Limited experience: polling about every 12 minutes ran without a confirmed throttle, though repeated network errors once looked like one. That is no guarantee. Get the user's agreement every trip.

At any throttle or challenge, stop all checking, tell the user, and don't retry until it's resolved.

## Per-day log

Keep one per park day so the next day can improve. Append as you go:

- Starting bookings and party
- Each trigger, with what was actually redeemed
- Each booking and move (old and new time), and who made it (agent or user)
- Failed attempts with the exact block message
- Gaps in coverage and why
- End summary: redeemed, booked, missed, what to change

Note the timezone on every entry. Don't count a booking as a ride unless it was redeemed.

## Ending the day

Stop when the park closes or no slots remain on any ride. Turn off the scheduled checks, send the summary, and list anything still held.
