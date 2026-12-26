# Ringtrove MCP server and Claude plugin

[Ringtrove](https://www.ringtrove.com) is a phone app for the numbers you already have at a telephony provider: Twilio, Telnyx, SignalWire, Vonage, Plivo, Sinch, Bandwidth, Bird, Infobip, Sonetel, Vapi, Bland AI or Retell AI. Its MCP server connects Claude, ChatGPT and other AI assistants to your Ringtrove account, so you can ask about your calls, texts and voicemail, and act on them, in a conversation.

The server is hosted, so there is nothing to run yourself:

| | |
|---|---|
| Address | `https://api.ringtrove.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, in your browser. No API key |
| [MCP Registry](https://registry.modelcontextprotocol.io) name | `com.ringtrove/ringtrove` |

This repository holds the Claude plugin, which adds that server and four skills. The server's own code is not here.

## What you need

- A Ringtrove account. The free plan works, and you can create it while connecting.
- An account at one of the providers above with at least one phone number. Your assistant can help you connect it.

## Connect

**Claude (web, desktop and mobile):** open [Connectors](https://claude.ai/customize/connectors), select Add, then Add custom connector. Paste the address, keep OAuth as the sign-in method, then connect and allow it in Ringtrove.

**Claude Code, server only:**

```
claude mcp add --transport http ringtrove https://api.ringtrove.com/mcp
```

Then enter `/mcp` in Claude Code, choose `ringtrove` and sign in.

**Claude Code, the plugin (server and skills):**

```
/plugin marketplace add mawaisch78-spec/ringtrove-mcp
/plugin install ringtrove@ringtrove
```

Then enter `/mcp`, choose `ringtrove` and sign in.

**Kiro:** select the button, then confirm in Kiro and sign in to Ringtrove in your browser.

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=ringtrove&config=%7B%22url%22%3A%22https%3A%2F%2Fapi.ringtrove.com%2Fmcp%22%7D)

**ChatGPT, VS Code and others:** follow the [setup guide](https://www.ringtrove.com/guides/mcp). Any assistant that supports remote MCP servers over HTTP with OAuth sign-in can use the address above.

## Tools

You choose what an assistant may do when you connect it. Reading is always on, and each of the other three groups can be switched off.

| Permission | Tools |
|---|---|
| Read | `get_overview`, `get_new_activity`, `list_conversations`, `get_conversation`, `list_calls`, `list_voicemails`, `find_contacts`, `list_scheduled_texts` |
| Texts and inbox | `send_text`, `schedule_text`, `cancel_scheduled_text`, `update_conversation`, `mark_voicemail`, `add_contact`, `set_blocked` |
| Calls | `place_call`, `hang_up` |
| Setup | `list_providers`, `connect_provider`, `get_provider_accounts`, `finish_provider_setup`, `list_provider_numbers`, `add_numbers`, `send_test_text`, `check_provider_health`, `search_numbers_to_buy`, `get_number_settings`, `update_number`, `set_business_hours`, `set_auto_reply` |

## Skills in the plugin

- `catch-up`: what you missed, grouped by person, urgent first.
- `reply-to-texts`: drafts replies to unanswered texts and sends only the ones you approve.
- `connect-provider`: connects a provider account and adds its numbers. Keys are typed on a Ringtrove page, never in the chat.
- `business-hours`: when your numbers ring, do not disturb, and automatic replies to missed calls.

## Try asking

- "What did I miss on my phone numbers today?"
- "Reply to my unread texts. Show me the drafts first."
- "Close the office line at 5 pm on Fridays."
- "Connect my Telnyx account to Ringtrove."

## Limits and safety

- Texts and calls reach real people and are billed by your provider at its own rates.
- A connection sends at most 60 texts and starts at most 20 calls an hour, and the same text isn't sent to the same person twice within two minutes.
- An assistant never starts a call spoken by an AI voice agent (Vapi, Bland AI, Retell AI). Calls it starts ring your own phone first, so you do the talking; otherwise it gives you a link to the Ringtrove keypad.
- An assistant can search for numbers to buy but can't buy one, release a number or change forwarding.
- Sign-in codes in your texts are hidden from the assistant unless you switch that off. Ringtrove recognises the usual wording, so it may miss some.
- Disconnect at any time in Ringtrove under Settings, AI assistants.

## Links

- [Setup guide](https://www.ringtrove.com/guides/mcp)
- [Privacy](https://www.ringtrove.com/privacy#assistants) and [terms](https://www.ringtrove.com/terms)
- [Support](https://www.ringtrove.com/support)

The files in this repository are under the MIT licence. Ringtrove itself is a hosted service with its own [terms](https://www.ringtrove.com/terms).
