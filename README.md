# Time Trakkr plugin

Connect your [Time Trakkr](https://timetrakkr.com) workspace to an AI client.
Ask about tracked time, budgets and profitability, log time, run timers, and
draft invoices, all under your own role in Time Trakkr.

This repository is the connector packaged in the open
[Agent Plugins](https://agent-plugins.org) format: `plugin.json` describes it
and `mcp.json` points at the Time Trakkr MCP server,
`https://timetrakkr.com/api/mcp`. It holds no code and no credentials.

## What the tools can do

You sign in with your Time Trakkr account, and every request follows the same
permissions as the app. Members never see rates or profitability. You choose
read-only or read and write access when you connect; read-only access can do
none of the actions in this section. Some tools need an add-on or a connected
account.

### Send and notify

HR admins can send performance reviews and anonymous surveys (both show a
preview first), send document requests, and set automatic reminder emails for
HR forms. Submitting, approving or returning a timesheet can notify the people
involved by email, Slack or in the app. Anyone can submit their own time-off
request. Owners and admins can start a backup right away to a destination
already connected (Google Drive, Dropbox or Box). Stopping a timer linked to a
Jira issue can write a worklog to Jira, hours on linked monday.com items can
be written to their board, and failed syncs can be retried.

### Publish and share

Anyone can share their own saved reports with a teammate in the workspace, who
sees only what their own access allows, and can prepare a link for sharing a
conversation, which they confirm in the app. Managers, admins and owners can
draft a scheduled client report. It is created paused: nothing is published or
emailed until a person resumes it in the app. Owners and admins can choose or
create the monday.com column that shows hour totals to everyone who can see
that board.

### Delete and remove

Owners and admins can delete extra-billed-hours entries, which lowers that
budget, remove coding-agent repository mappings, and clear a client contact's
details. Managers, admins and owners can clear budgets and take a project out
of an engagement. Anyone can dismiss their own pending monday.com entries,
unlink a work item from their own time, and replace a receipt on their own
expense. No tool deletes time entries, expenses, clients, projects or
invoices.

### Change access, roles and locks

Owners and admins can change a member's role to admin, manager or member
(never to owner, and never their own), change workspace settings, set
coding-agent rates and model prices, and create, disable or replace the access
tokens of agent members. Managers, admins and owners can approve timesheets,
which locks them, or return them, and can change how a project bills,
including its fixed fee. Anyone can submit their own week, which locks it
until it is decided. HR admins can update the workspace's internal list of who
has access to which systems. That list is a record only: it does not create or
remove accounts anywhere else.

### Payments

No tool charges a card, moves money or processes payments, and no tool sends
an invoice. Owners and admins can create draft invoices, including from an
estimate; they are reviewed and sent in the Time Trakkr app, never by these
tools.

## Install in Perplexity

Custom plugins need a paid Perplexity plan.

1. In Perplexity, open **Plugins → Add custom → Import plugin from GitHub**.
2. Paste `https://github.com/time-trakkr/time-trakkr-plugin`, in lowercase
   exactly as written. Perplexity does not find the repository with capital
   letters in the owner name.
3. Open the Time Trakkr connector the plugin adds and sign in with your Time
   Trakkr account. Choose read-only, or read and write if you want the tools to
   make changes.

Disconnect at any time under **Integrations** in Time Trakkr.

## Other clients

Claude, ChatGPT, Gemini CLI, Cursor and others connect to the same server
directly. Setup for each is in the
[help article](https://timetrakkr.com/help/integrations/mcp-and-ai-clients).

For logging AI coding-agent sessions as time, see
[Time-Trakkr/agent-plugins](https://github.com/Time-Trakkr/agent-plugins).

## Support

https://timetrakkr.com/contact · hello@timetrakkr.com
