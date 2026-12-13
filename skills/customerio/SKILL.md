---
name: customerio
description: >
  Customer.io MCP bootstrap. Use only when the user asks for a Customer.io
  task or the conversation is clearly about their Customer.io account:
  creating a Customer.io account, Journeys automations, campaigns, broadcasts,
  profiles, segments, newsletters, transactional and in-app messages, Design
  Studio emails, components and global styles, Data Pipelines (CDP) sources,
  destinations, reverse ETL and identify/track events, JavaScript, Node, iOS,
  Android, React Native, Expo and Flutter SDK setup, builder onboarding,
  sandbox testing, Live Activities, billing, going live, and fly.customer.io /
  cdp.customer.io errors.
---

# Customer.io

Customer.io tools come from this plugin's `customerio` MCP server (`mcp.customer.io`). In Hermes they are named `mcp__customerio__<tool>`, so `cio_prime` is `mcp__customerio__cio_prime`. Connecting opens Customer.io in the browser, where the user signs in and picks accounts, workspaces and permissions. Don't add a second Customer.io MCP server, paste a personal MCP URL, or put API keys in this plugin.

If no `mcp__customerio__` tools are available, or a call says the server needs sign-in, the user signs in first: `hermes mcp login customerio` in a terminal, or the Customerio row on Hermes Desktop's Connections page. Then they run `/reload mcp` or start a new session.

## No Customer.io account yet?

The user can create one while connecting. Don't send them to sign up on the website.

1. Ask the user to connect this plugin's `customerio` MCP server. If the browser isn't signed in to Customer.io, the page that opens starts on creating an account. Someone who already has an account chooses Log in on that page.
2. They enter their email, then the code Customer.io emails them, and choose a data center, United States or Europe. The data center can't be changed later. No password is needed. The code goes into the browser page, so don't ask for it in chat.
3. If no code comes and Customer.io's email says they already have an account, they choose Sign in on that page. An account made from an AI client has no password yet, so they use **Forgot password?** to set one, then connect again.
4. If the browser is already signed in to Customer.io, the page goes straight to the access screen, and the connection uses that login. For a new account, they sign out of Customer.io in that browser and connect again.
5. Once they allow access, call `mcp__customerio__cio_prime` and carry on. If they end up in the Customer.io app or don't come back connected, ask them to connect again.

To use the Customer.io web app later, a new account sets a password with **Forgot password?** on the sign-in page.

### Already working in the `cio` CLI?

Use this only if the user is already working in the `cio` CLI or asks to sign up from it. Install the CLI (`npm install -g @customerio/cli`) only if they ask.

1. Run `cio skills read cio/auth.md` and follow its signup section (`cio auth signup start`, then `cio auth signup verify`).
2. Signup emails the user a code. Ask the user for it and wait. Never guess a code.
3. After signup, keep going with the CLI: run `cio prime` and follow its rules.
4. To use this plugin's MCP server with the new account: if the `signup verify` response has an `mcp` object, MCP is already on, so connect the MCP server. If it doesn't, an account admin turns on **Customer.io MCP** at https://fly.customer.io/settings/ai first.

## Once connected

Call `mcp__customerio__cio_prime` before any other Customer.io tool and follow what it returns. It lists the skills this account has. Read the one for the task with `mcp__customerio__cio_skills_read`:

| Need | Skill |
| --- | --- |
| Automations, broadcasts, profiles, segments, messaging | `fly-api` |
| Design Studio emails, components, global styles | `design-studio` |
| Pipelines sources, destinations, reverse ETL | `cdp-api` |
| Website, backend or app integration | `cio` |
| iOS, Android, React Native, Expo or Flutter SDKs | `mobile-sdk` |
| Analysis, campaign review, Liquid | `recipes` |

## If a call is declined, or nobody can answer

- If Hermes declines or blocks a Customer.io call, stop and tell the user which call it was and why. Don't retry it, and don't reach Customer.io another way, such as the `cio` CLI or direct HTTP.
- In a run where nobody can answer (a cron job or a one-shot `hermes chat -q` turn), stop and report when the task needs a sign-in, an emailed code or the user's confirmation. Don't start a login and don't wait for an answer.
