# Meeting.ai for OpenClaw

Start a meeting and search your meeting summaries, transcripts, action items, and visual notes from in-person or on Zoom, Google Meet, and Teams meetings.

## Overview

The Meeting.ai plugin connects OpenClaw to your Meeting.ai account. Find what was decided,
read notes and transcripts, and turn a meeting into a follow-up, a task list, or a plan, from
any chat where you talk to your agent.

The plugin uses [Meeting.ai's hosted MCP server](https://meeting.ai/en/docs/developers/connect-meeting-ai).
Sign in with your Meeting.ai account to get started. No API key or local server is required.

## Quick start

### 1. Install the plugin

```bash
openclaw plugins install clawhub:@meeting-ai/meeting-ai
```

You can also find **Meeting.ai** on [ClawHub](https://clawhub.ai/meeting-ai) and install it
from the OpenClaw Control UI.

### 2. Connect your Meeting.ai account

**Installing the plugin is the first step. Connect your account before using Meeting.ai tools.**

1. In the OpenClaw Control UI, open **Customize**, then **Meeting.ai**.
2. Under **Accounts**, choose **Sign in**.
3. Sign in to Meeting.ai in your browser and click **Allow access**.

OpenClaw then shows the account as **Connected**. If you do not have a Meeting.ai account
yet, you can start free at [meeting.ai](https://meeting.ai).

### 3. Try it out

Ask OpenClaw:

> Summarize the decisions and action items from my last meeting.

Once OpenClaw retrieves your meeting from Meeting.ai, you're connected. You can also try:

- Draft the follow-up email for my last client meeting, with decisions, owners and next steps.
- Before my 3pm sync, find what we decided about pricing in my past meetings.
- Make a task list from the action items of this week's meetings, with the owners.
- Send the Meeting.ai notetaker to my Google Meet and take notes.
- Turn the design review into a one-page Visual Note that I can share.

## What it can reach

- Only your Meeting.ai account: the meetings, notes, transcripts, contacts and Drive files in
  the workspaces that you belong to.
- OpenClaw acts as you. It cannot do more than your own Meeting.ai account can do in those
  workspaces.
- It writes only when you ask it to. You can end the connection at any time in Meeting.ai,
  under **Settings › MCP & CLI**.

## Troubleshooting

### Installed, but Meeting.ai tools are unavailable

Check that the plugin is enabled, then open its page in the Control UI and sign in under
**Accounts**. Installation does not sign you in automatically. Start a new session after you
sign in.

### A tool says that you are out of Coins

Nothing is wrong with the connection. Recording, Visual Notes, and image and audio generation
use Meeting.ai Coins. See [Coins and billing](https://meeting.ai/en/docs/billing/coins-and-billing).

### The connection stopped working

Open the plugin page in the Control UI and sign in again under **Accounts**. For more help, see
[Connect Meeting.ai through MCP](https://meeting.ai/en/docs/developers/connect-meeting-ai) or
write to support@meeting.ai.

## Links

- [Connect Meeting.ai through MCP](https://meeting.ai/en/docs/developers/connect-meeting-ai)
- [Meeting.ai docs](https://meeting.ai/en/docs)
- [Coins and billing](https://meeting.ai/en/docs/billing/coins-and-billing)
- [Privacy policy](https://meeting.ai/privacy)
- [Terms of service](https://meeting.ai/terms)
- Support: support@meeting.ai

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The Meeting.ai name, logo and artwork
are trademarks of Meeting.ai and are not licensed under the Apache License.
