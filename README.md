# Ringtrove for Claude

[Ringtrove](https://www.ringtrove.com) is a phone app for the numbers you already have at a telephony provider: Twilio, Telnyx, SignalWire, Vonage, Plivo, Sinch, Bandwidth, Bird, Infobip, Sonetel, Vapi or Bland AI. This plugin connects Claude to your Ringtrove account, so you can ask about your calls, texts and voicemail, and act on them, in a conversation.

It works in Claude (web, desktop and mobile), Cowork and Claude Code.

## What you need

- A Ringtrove account. The free plan works, and you can create it while connecting.
- An account at one of the providers above with at least one phone number, or the `connect-provider` skill to connect one.

## What's inside

- **The Ringtrove connector** (`https://api.ringtrove.com/mcp`). You sign in to Ringtrove and choose what Claude may do: reading is always on, and sending texts, placing calls and changing your set-up are separate permissions.
- **Four skills** that show Claude how to use it well:
  - `catch-up`: what you missed, grouped by person, urgent first.
  - `reply-to-texts`: drafts replies to unanswered texts and sends only the ones you approve.
  - `connect-provider`: connects a provider account and adds its numbers. Keys are typed on a Ringtrove page, never in the chat.
  - `business-hours`: when your numbers ring, do not disturb, and automatic replies to missed calls.

## Install

**In Claude or Cowork:** find Ringtrove in the directory and add it, then connect it under Connectors on the plugin's page.

**In Claude Code:**

```
/plugin marketplace add mawaisch78-spec/ringtrove-mcp
/plugin install ringtrove@ringtrove
```

Then run `/mcp`, choose `ringtrove` and sign in.

## Try asking

- "What did I miss on my phone numbers today?"
- "Reply to my unread texts. Show me the drafts first."
- "Close the office line at 5 pm on Fridays."
- "Connect my Telnyx account to Ringtrove."

## Limits and safety

- Texts and calls reach real people and are billed by your provider at its own rates.
- A connection sends at most 60 texts and starts at most 20 calls an hour, and the same text isn't sent to the same person twice within two minutes.
- Claude never starts a call spoken by an AI voice agent (Vapi, Bland AI). Calls it starts ring your own phone first, so you do the talking; otherwise it gives you a link to the Ringtrove keypad.
- Claude can search for numbers to buy but can't buy one, release a number or change forwarding.
- Sign-in codes in your texts are hidden from Claude unless you switch that off.
- Disconnect at any time in Ringtrove under Settings, AI assistants.

## Links

- [How the connector works](https://www.ringtrove.com/guides/mcp)
- [Privacy](https://www.ringtrove.com/privacy#assistants) and [terms](https://www.ringtrove.com/terms)
- [Support](https://www.ringtrove.com/support)

The files in this repository are under the MIT licence. Ringtrove itself is a hosted service with its own [terms](https://www.ringtrove.com/terms).
