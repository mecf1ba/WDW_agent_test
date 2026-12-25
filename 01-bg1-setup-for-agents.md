---
name: bg1-setup-for-agents
description: Give an AI agent working access to BG1 for Lightning Lane Multi Pass, and keep the Disney session healthy. Use before any availability check, booking or change.
---

# BG1 setup for agents

## What BG1 is

An unofficial browser client that runs inside a signed-in Disney web session and makes the same requests as Disney's apps. Source: https://github.com/joelface/bg1. Setup page: https://joelface.github.io/bg1/.

- It reads availability and plans, and books or modifies Multi Pass selections.
- It does **not** buy Multi Pass or Single Pass. Purchases happen in the My Disney Experience app.

## Before you start

- The user's explicit OK to sign into their Disney account with an unofficial tool.
- A safe way to sign in: a secret store the user fills, or the user signing in to the agent's browser themselves. Never take a password in chat, and never write it into a file, log or message.
- For one-time codes: read access to the user's email if they allow it, or the user relays each code.
- A browser you can script, with a profile that keeps cookies between runs.

## Loading BG1

A person uses a bookmarklet or userscript (see the setup page). An agent can do the equivalent:

1. Open `https://disneyworld.disney.go.com/vas/`.
2. A bare JSON `404 Not Found` page here is **normal**. It is just the blank page BG1 loads on.
3. Add the BG1 script to the page:
   ```js
   const s = document.createElement('script');
   s.type = 'module';
   s.src = 'https://joelface.github.io/bg1/bg1.js';
   document.body.appendChild(s);
   ```
4. Wait about 10 seconds.
5. **Healthy** means you see the BG1 interface with `LL`, `Times` and `Plans`, pick the right park and date, and get real data.

This script URL worked in 2026. If loading fails, check the setup page for the current method.

## Signing in

- If a sign-in form appears: enter the account email, continue, then use "Having trouble logging in? Send a one-time code" and get the code from the user or their inbox. A stored password is the other route.
- Disney emails the account holder on every new sign-in. Tell the user to expect it.
- Per BG1's docs, its access token lasts 24 hours. Expect to sign in again during a multi-day trip.
- Check the session **before the park opens**, not after the first redemption.

## The expired-session trap

An expired web login can look like a Disney outage: the `/vas/` page shows its usual 404 and no BG1 booking button appears. Mistaking one for the other can lose hours of coverage and leave the user to book by hand.

So when BG1 doesn't appear:

1. The 404 text alone tells you nothing. It's there when everything works.
2. Another Disney page showing the user as signed in does not prove the BG1 session is valid.
3. Load BG1 again and look for a sign-in prompt. Sign in fresh before concluding anything is down.
4. Only call it an outage after a fresh sign-in also fails.
5. Meanwhile, tell the user you can't see or change their bookings, so they can use the app.

## App and browser conflicts

The agent's browser session and the user's Disney app can sign each other out. The user may see the app asking them to log in again while the agent is working.

- When the user says they're in the app (buying passes, for example), stay out of Disney and BG1 until they're done. Agree on an end time.
- Warn them this can happen.

## Operating habits

- Release the browser between checks and reload BG1 each time.
- After any booking or change, open `Plans` and confirm the ride, window and guests.
- Disney shows park time (Eastern for Walt Disney World). If the user thinks in another timezone, give both.
- To back out of a modify screen, choose the option that keeps the existing booking. Opening modify can preselect a different time, so never confirm unless that is the change you want.
