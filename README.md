# Customer.io plugin for Hermes

Connect Hermes to your Customer.io accounts and workspaces with read, write,
and delete access through OAuth.

New to Customer.io? Create your account while you connect.

Official Customer.io plugin for **Hermes Agent**: the hosted **MCP connector**
plus a **skill** for Journeys, Data Pipelines, Design Studio, and SDK setup.

The bundled skill points Hermes to instructions the MCP server supplies
(`cio_skills_read`), so they update with the product without a plugin release.
This package is a portable Hermes plugin (`plugin.json`, `mcp.json`, `skills/`)
and ships no code.

## What Hermes can do today

- Build and edit automations (campaigns), broadcasts, and newsletters
- Create segments from plain-English audience definitions
- Inspect and update customer profiles and attributes
- Draft, QA, and publish emails in Design Studio
- Analyze deliveries, opens, clicks, and conversions; diagnose deliverability
- Set up integrations with your data warehouse, CRM, and other tools
- Add the SDKs to your apps

Try: "Analyze last month's welcome automation performance." "Build a segment
of users inactive for 90 days." "Draft a re-engagement email and QA it." "Why
did deliveries drop this week?"

## Install

From the Hermes plugin catalog:

```
hermes plugins install customerio
```

To install the latest commit from this repository instead, outside the
reviewed catalog pin:

```
hermes plugins install customerio/hermes-plugin
```

The plugin needs Hermes v1.0.0 or later. This plugin installs turned off unless
you enable it at the prompt: answer `y` to `Enable 'customerio' now? [y/N]`. To
turn it on later, run `hermes plugins enable customerio`. In Hermes Desktop the
plugin is under **Hermes Market → Plugins**.

To update a catalog install to the latest reviewed commit, run
`hermes plugins update customerio`.

## Connect

The plugin bundles the hosted connector (`mcp.customer.io`) as one MCP server,
`customerio`. You sign in with OAuth and choose accounts, workspaces, and
permission scopes when you connect. No API keys or service-account tokens
belong in this package.

If you already have a Customer.io account, an account admin has to turn on
**Customer.io MCP** first, at https://fly.customer.io/settings/ai (**Account
settings → AI**). If sign-in works but every call then fails with a 403, that
setting is probably off.

At every sign-in, check the ticks on Customer.io's consent page before you
allow access: the account, the workspaces and the permissions. The page can
open with choices already made. In our tests it sometimes had an account
ticked, or the account and workspace from the sign-in before, and drafts
(`write`), settings (`configure`) or live sends (`write:live`) ticked;
sensitive data (`read:sensitive`) was never ticked. `read` is required.

Finish signing in in the browser within five minutes; Hermes stops waiting
after that. If time runs out, start again: choose **Reconnect** again in
Desktop, or run `hermes mcp login customerio` again. In our tests on Hermes
v1.0.2 and v1.0.5, Desktop showed an HTTP 401 "Authorization required" notice
after a timeout. On v1.0.5 the notice stayed on screen after the next sign-in
worked; you can close it. Signing in to the plugin's server keeps the token in
your Hermes profile and doesn't write the server into `config.yaml`.

### Sign in from Hermes Desktop

1. Open **Connections**. The plugin's server is the **Customerio** row; choose
   **Manage**. The panel names it "Provided by plugin customerio". Before your
   first sign-in, our tests on Hermes v1.0.2 and v1.0.5 showed a green
   **CONNECTED** badge beside the name and the status **Error** below it.
   Sign in as below; **Error** can also mean another connection problem.
2. Open the panel's **⋯** menu (**More options**) and choose **Reconnect**. If
   the panel shows **Authenticate** instead, choose that.
3. When the browser tab says "Authorization received", go back to Hermes and
   wait for the panel to show **On** and a tool count. Choose **Review all**
   to see each tool.

In our tests on Hermes v1.0.2 and v1.0.5, Desktop showed "MCP reload failed"
with `mcp_servers_unavailable` right after a sign-in that worked, and after a
tool was turned off. **On** in the panel means the sign-in worked. A chat you
have open may still have its old tools, and **Review all** shows the saved
setting, not what an open chat has loaded. Before you rely on a tool being off
in a chat, reopen the chat once it is idle. If Customer.io tools are missing
in your next chat, choose **Reconnect** again.

### Sign in from the terminal

```
hermes mcp login customerio
```

The first time, Hermes prints "Server 'customerio' has no auth configured —
setting up OAuth for it." It opens a browser when it can; otherwise, open the
link it prints. Then restart Hermes, or run `/reload mcp` in a session. To
sign in again later, run `hermes mcp login customerio` again.

`hermes mcp list`, `hermes mcp get` and `hermes mcp test` show only servers in
`config.yaml`. With just the plugin installed, `hermes mcp list` says "No MCP
servers configured"; the plugin's server is still there.

### Asking for fewer permissions

Hermes asks Customer.io for every permission the server offers: `read`,
`read:sensitive`, `write`, `write:live` and `configure`. You choose which ones
to grant on the consent page. The plugin's server always asks for all five.

To ask for less, sign in through a `config.yaml` entry with the same name,
`customerio`, and set `oauth.scope` before you sign in. The entry takes the
place of the plugin's server, and the plugin still provides the skill. The
entry keeps the plugin's `trust: untrusted` only while the plugin is enabled,
so set it in the entry too:

```
hermes config set mcp_servers.customerio.url https://mcp.customer.io/mcp
hermes config set mcp_servers.customerio.auth oauth
hermes config set mcp_servers.customerio.trust untrusted
hermes config set mcp_servers.customerio.oauth.scope "read write"
hermes mcp login customerio
```

While this entry exists, Hermes ignores
`plugins.mcp_tools.customerio.exclude`, so a tool you turned off for the
plugin's server is on again. Turn it off under the entry instead (see Turning
tools off).

### Turning tools off

Hermes applies tool exclusions when it loads MCP servers. A session that is
already open keeps the tool until MCP reloads.

- **Hermes Desktop:** in **Connections**, choose **Manage** on the
  **Customerio** row, then **Review all** under **Tool permissions**, and turn
  off **Cio delete api**. Desktop saves the change and asks Hermes to reload
  MCP. A chat that is busy keeps its tools until MCP reloads again or you
  reopen the chat. Right after a sign-in the list can show no Read, Write or
  Destructive labels. On v1.0.5 the labels appeared when we loaded the page
  again; on v1.0.2 we restarted Hermes and loaded the page again. Desktop lists
  `cio_write_api` under **Destructive**, next to the delete tool, so to keep
  writes, turn off only **Cio delete api**. A group switch in the panel can
  stay on when only some of its tools are on; **Review all** shows each tool.
- **Terminal, plugin's server:** run
  `hermes config set plugins.mcp_tools.customerio.exclude '[cio_delete_api]'`.
  Nothing reloads by itself for this setting: run `/reload mcp` in the session
  or restart Hermes. If you edit `config.yaml` by hand instead, put `mcp_tools`
  under the existing `plugins:` key; a second top-level `plugins:` key makes
  Hermes ignore the whole settings file. This setting is ignored while a
  `customerio` entry exists under `mcp_servers`.
- **Terminal, config entry:** run
  `hermes config set mcp_servers.customerio.tools.exclude '[cio_delete_api]'`.
  An open Hermes CLI session notices changes under `mcp_servers` and reloads by
  itself unless `mcp.auto_reload_on_config_change` is false. Otherwise, run
  `/reload mcp` (Hermes asks first by default; on v1.0.5, `/reload mcp now`
  skips the question) or restart Hermes.
- **Both terminal commands replace the whole list.** If you've already turned
  a tool off, name it again along with `cio_delete_api`.
- **Check:** in the Hermes CLI, run `/tools` with no argument. It lists the
  session's tools, and `mcp__customerio__cio_delete_api` should be gone.
  `/tools list` and `hermes mcp test` don't show this: the first prints the
  filters saved for `config.yaml` entries, the second everything the server
  offers.
- **An include list wins.** If the setting has an `include` list, `exclude` is
  ignored. Remove the tool from the include list instead.

Turning off the delete tool still leaves `cio_write_api`, which makes POST, PUT
and PATCH requests, including sends your permissions allow.

### Regions and new accounts

The plugin uses the server URL `https://mcp.customer.io/mcp` for both US and
EU accounts. The account's home region is resolved after login, so
users never pick a data center to connect.

No Customer.io account yet? The same window lets you create one with your email
and a code Customer.io emails you, then continues to the workspace and scope
choice. You choose the new account's data center there, once.

Do not paste a personal MCP URL. Do not add a second Customer.io MCP server
under another name.

## Two Customer.io rows

You may see two Customer.io rows on the Hermes Desktop **Connections** page:

- **Customer.io**, with **Connect**: Nous's hosted Customer.io connector, with
  its own sign-in. It shares no sign-in with this plugin.
- **Customerio**: this plugin's server. Its panel says "Provided by plugin
  customerio".

If your `config.yaml` already has a `customerio` entry under `mcp_servers`,
that entry takes precedence over the plugin's server, and installing the plugin
doesn't change it. While the plugin is enabled, the entry keeps the plugin's
`trust: untrusted` unless it sets `trust` itself. Without the plugin, an entry
with no `trust` is fully trusted (`full`).

## Approvals

The plugin marks its server `trust: untrusted`, so Hermes asks you before each
call to this server, read tools included, until you approve that tool for the
session or permanently. YOLO mode and `approvals.mode: off` turn the prompts
off.

In a Hermes CLI chat the prompt is titled "Dangerous Command", for read tools
too, and offers **Allow once**, **Allow for this session**, **Add to permanent
allowlist**, **Deny** and **Show full command**. Each choice covers that one
tool, `cio_delete_api` included. A choice of **Allow for this session** or
**Add to permanent allowlist** covers every later call of that tool, for the
session or from then on. On `cio_write_api`, that means every later write,
sends included. Read tools get the same warning that the tool "may modify
external state"; Customer.io marks these tools as read-only. Hermes saves
**Add to permanent allowlist** in `config.yaml` under `command_allowlist` as
`mcp:customerio/<tool>`; remove the entry to be asked again. The session
where you chose it keeps its approval until it ends.

In Hermes Desktop the prompt says "Approval needed" and offers **Reject**,
**Always allow…** and **Run**. **Run** allows that one call, and the
**Always allow…** menu has the session and permanent choices. The prompt calls
the server "UNTRUSTED" because this plugin sets `trust: untrusted`, which is
the setting that makes Hermes ask.

In cron jobs and one-shot `hermes chat -q` turns nobody can answer, so unless
YOLO mode or `approvals.mode: off` is on, Hermes declines every call to a tool
that isn't on `command_allowlist`, read tools included. Put each tool the job
uses there; in our test a read-only question used `cio_prime`,
`cio_auth_status`, `cio_schema` and `cio_read_api`.

Sign in once interactively before you use Customer.io unattended. When Hermes
connects on its own in a cron job or a one-shot turn, it doesn't start a
browser sign-in; without a saved sign-in, the Customer.io tools are simply
missing. `hermes mcp login customerio` does start a sign-in, because you asked
for it. It opens a browser when it can; otherwise, open the link it prints.

## Permissions and safety

Hermes can reach only the Customer.io accounts and workspaces you choose when
you connect, and only what your own Customer.io role allows. You also choose
what it can do:

- `read`: Read workspace data such as automations, segments, people, messages,
  and delivery metrics. Profile attributes your workspace marks as sensitive
  need a separate permission (`read:sensitive`).
- `write`: Create and edit automation drafts, segments, emails, people, and
  other content.
- `write:live`: Edit live data: send messages, manage subscriptions and
  suppressions, and publish automations.
- `configure`: Change integrations, webhooks, and workspace settings.

In our test, with `read` and `write` granted, creating a segment worked;
deleting it was refused for lack of `write:live`. Grant only what the task
needs.

Account admins can turn the MCP off and decide whether connections may edit
live data or see sensitive data.

Reads, writes, and deletes go through separate tools (`cio_read_api`,
`cio_write_api`, `cio_delete_api`); Hermes names them
`mcp__customerio__cio_read_api` and so on, and approves each tool separately
(see Approvals). Skills kept current on the server (`cio_skills_list` /
`cio_skills_read`) and schema lookup (`cio_schema`) guide Hermes through
complex work like automation wiring, segment conditions, and email design,
scoped to your account's plan.

Before any write or delete, Customer.io's tools tell the agent to name the
account, workspace and region it will change and wait for your yes, and the
server is built to refuse a call whose names don't match. Writes can be
previewed with a dry run first. Your Customer.io password never passes through
Hermes. You sign in with OAuth and choose accounts, workspaces, and permission
scopes when you connect.

## Disclosure (Hermes plugin catalog)

- Every tool call goes to Customer.io's hosted MCP server with the agent's
  request, and results from the workspaces you chose, including people's
  profile data, go into the conversation and so to your model provider.
- `cio_read_api`, `cio_write_api` and `cio_delete_api` call Customer.io's APIs,
  so what Hermes can do through them is bounded by the permissions you grant,
  your role and your admin's settings, not by a fixed list of operations.
- Hermes registers its own OAuth client and keeps the token in your Hermes
  profile (`mcp-tokens/customerio.json`).
- The tool list, and the instructions the agent reads from the server
  (`cio_prime`, about 25,000 characters, and the skills behind
  `cio_skills_read`), are served by the server and can change without a plugin
  update.
- `cio_feedback` sends the agent's feedback about the MCP server to
  Customer.io. Along with the message, Customer.io's team receives the names
  and IDs of the accounts your connection can reach, your workspace IDs and the
  name of your AI client. The server removes personal data and secrets before
  anything reaches the team. Hermes's approvals apply to it as to every call to
  this server (see Approvals), and you can turn it off like the delete tool
  (see Turning tools off).
- The plugin runs no local process and no shell commands of its own, reads
  nothing outside Hermes, and has no telemetry of its own. The skill uses the
  Customer.io CLI (`cio`) only if you already work in it or ask for it, through
  Hermes's terminal tool and its approvals. If you ask, the agent can install
  the CLI with `npm install -g @customerio/cli`. If you sign up through the
  CLI, the agent asks you for the emailed signup code in chat, so the code can
  reach your model provider; signing up in the browser keeps it in the
  browser.

## Ending access

- **In Customer.io:** go to **Personal settings** and find **Connected
  clients** under **MCP**. On the connection's card, click **Manage access**,
  then **Revoke**, and confirm. Customer.io's docs note that removing
  Customer.io inside your AI client doesn't always end the connection. Each
  sign-in from Hermes registers a new client named "Hermes Agent", so you may
  see more than one; revoke each one you no longer use.
- **In Hermes:** `hermes mcp logout customerio` deletes the saved sign-in, for
  the plugin's server or a config entry. Uninstalling the plugin doesn't delete
  it, so sign out first. For a config entry, `hermes mcp remove customerio`
  removes the entry and its saved sign-in.
- **To stop using it but stay signed in:** `hermes mcp disable customerio`, or
  turn off **Available to this agent** in the row's panel in Desktop.
  `hermes mcp enable customerio` turns it back on. For the plugin's server,
  neither command reloads an open session by itself: run `/reload mcp` there
  or restart Hermes.

## Docs

- MCP setup, permissions and revoking access:
  https://docs.customer.io/ai/mcp/get-started/
- Privacy policy: https://customer.io/legal/privacy-policy

## License

MIT — see [LICENSE](LICENSE).
