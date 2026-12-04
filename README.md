# Meeting.ai for OpenClaw

Record, read, and share your meeting notes with OpenClaw.

With meeting notes as context, OpenClaw can get things done accurately from what was decided
in your meetings.

Connect OpenClaw with your Meeting.ai account to get access to your meeting summaries,
transcripts, and visual notes, from in-person meetings and from Zoom, Google Meet, and Teams.

Once connected, ask OpenClaw to...

- Brief me before my 3pm sync, find what we decided about pricing in last week's update
- Send the Meeting.ai notetaker to my Google Meet and take notes
- Summarize the decisions and action items from my last meeting
- Create a slide based on our decision from yesterday's project standup meeting
- Draft the follow-up email for my last client meeting, with decisions, owners and next steps
- Give me a one-page visual note from yesterday's design review that I can share

OpenClaw can only see the meeting notes that your Meeting.ai account can access. Sending the
notetaker to an online meeting requires a subscription plan.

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

To disconnect later, open **Settings › MCP & CLI** in Meeting.ai.

### 3. Try it out

Ask OpenClaw:

> Summarize the decisions and action items from my last meeting.

Once OpenClaw retrieves your meeting from Meeting.ai, you're connected.

## Troubleshooting

### Installed, but Meeting.ai tools are unavailable

Check that the plugin is enabled, then open its page in the Control UI and sign in under
**Accounts**. Installation does not sign you in automatically. After you sign in, send your
message again.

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
