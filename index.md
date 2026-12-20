---
layout: default
title: How Ringtrove turns your Twilio or Telnyx number into a phone
description: >-
  Ringtrove is a phone app for numbers you already hold at Twilio, Telnyx and ten other providers:
  how it connects, what it can't do, and its Claude plugin.
permalink: /
last_modified_at: 2026-12-20
image:
  path: /assets/ringtrove-social-1200x630.png
  width: 1200
  height: 630
  alt: "Ringtrove: a proper phone app for the numbers you already pay for. Calls, texts, voicemail."
---

# How Ringtrove turns your Twilio or Telnyx number into a phone

Ringtrove is a phone app for the numbers you already have at Twilio, Telnyx and ten other providers: SignalWire, Vonage, Plivo, Sinch, Bandwidth, Bird, Infobip, Sonetel, Vapi and Bland AI. Calls, texts and voicemail for every number arrive in one place, and your provider keeps billing you directly, at its own rates.

If you want to use your Twilio number as a phone, that means a Twilio softphone in the browser, one inbox to reply to texts from any of your numbers, and voicemail with your own greeting. You paste your provider's API keys once. Ringtrove adds no fee per minute or per message.

Sign up at [www.ringtrove.com](https://www.ringtrove.com). This page is the GitHub home of Ringtrove's [open-source plugin for Claude](#can-i-use-it-from-claude), and sets out what works with each provider and where your keys live.

*Last checked 20 December 2026.*

## Who is Ringtrove for?

People and small teams who already have numbers at one of these providers, often from an app they built or an old phone system. It suits light or uneven use, callers outside the US and Canada, and numbers at more than one provider.

Ringtrove is not a carrier. It sells no numbers, minutes or messages. If you want one bill with minutes included, a team on iPhones, a CRM integration or an AI agent that answers calls, a per-seat business phone app will probably suit you better.

## Where can I use it today?

| Where | Status on 20 December 2026 |
|---|---|
| Web app | Live at [www.ringtrove.com](https://www.ringtrove.com) |
| Claude connector (MCP server) | Live. Add it as a custom connector, as shown [below](#can-i-use-it-from-claude). Not yet in Claude's connector directory |
| Claude plugin | On GitHub. Install it in Claude Code with two commands |
| Android app | In testing. Not yet on Google Play |
| Chrome and Edge extension | Built. Not yet published |
| iPhone | No iPhone app. Open the web app in Safari and add it to your Home Screen |

One account and one plan cover all of them. Plans are bought on the web.

## Which providers work, and what works with each?

What a number can do depends on its provider. This is Ringtrove's own provider list on 20 December 2026. The Android column describes the Android app, which is in testing.

| Provider | Calls in the browser | Calls ring on Android | Texts | Pictures (MMS) | Voicemail | Transcripts |
|---|---|---|---|---|---|---|
| [Twilio](https://www.ringtrove.com/guides/twilio) | Yes | Yes | Yes | Yes | Yes | Yes |
| [Telnyx](https://www.ringtrove.com/guides/telnyx) | Yes | Yes | Yes | Yes | Yes | Yes |
| [Vonage](https://www.ringtrove.com/guides/vonage) | Yes | Yes | Yes | US and Canada only | Yes | Yes |
| [Infobip](https://www.ringtrove.com/guides/infobip) | Yes | Yes | Yes | Yes | Yes | No |
| [SignalWire](https://www.ringtrove.com/guides/signalwire) | Yes | No | Yes | Yes | Yes | No |
| [Plivo](https://www.ringtrove.com/guides/plivo) | Yes | Not yet | Yes | US and Canada only | Yes | Yes |
| [Sinch](https://www.ringtrove.com/guides/sinch) | Yes | No | Yes | No | No | No |
| [Bandwidth](https://www.ringtrove.com/guides/bandwidth) | Beta, switched on by Bandwidth support | No | Yes | Yes | Yes | Yes |
| [Bird](https://www.ringtrove.com/guides/bird) | No. Rings your own phone first | No | Yes | To +1 numbers only | No | No |
| [Sonetel](https://www.ringtrove.com/guides/sonetel) | No. Rings your own phone first | No | No | No | No | No |
| [Vapi](https://www.ringtrove.com/guides/vapi) | You talk to your assistant, not a person | No | No | No | No | No |
| [Bland AI](https://www.ringtrove.com/guides/bland) | Run by your AI agent | No | On some Bland plans | No | No | No |

Call recording, transfer and verified caller ID work on Twilio, Telnyx and SignalWire. Three-way calls work on Twilio. A phone menu works on Twilio, Telnyx, SignalWire and Plivo.

**How far this is tested.** So far Ringtrove has been tested most on live Twilio accounts. Support for the others follows each provider's API documentation, and some of it is not yet confirmed on a live account. If something here doesn't match what you see, write to [support@ringtrove.com](mailto:support@ringtrove.com).

### Limits to know before you connect

- **Telnyx.** Calls reach the US and Canada only until you add countries to the "Ringtrove" outbound voice profile. New Level 1 accounts are limited to 10 outbound calls an hour.
- **Vonage.** Incoming texts arrive only once the SMS setting is Messages API. Caller ID is always a Vonage number.
- **Plivo.** Plivo no longer offers native mobile SDKs ([Plivo](https://www.plivo.com/docs/voice/client/androidios/overview)), so Android calls would need a SIP connection that isn't proven yet.
- **Sinch.** Only one device rings for each incoming call.
- **Bird and Sonetel.** Ringtrove rings your own phone first, and incoming calls show within about 15 minutes. Sonetel has no API keys, so Ringtrove signs in with a Sonetel user's email and password, kept encrypted.
- **Vapi and Bland AI.** Every call is run by your AI assistant or agent. You can't talk to the other person yourself.

The rest is at [www.ringtrove.com/providers](https://www.ringtrove.com/providers).

## What does Ringtrove change in my provider account?

Ringtrove creates what calls need, with "Ringtrove" in the names, and lists every key, app and endpoint it created on the account's page in its Settings. On Twilio that is a Standard API key, a TwiML App and push credentials. On SignalWire it includes a Subscriber, which SignalWire bills at about $3 a month.

Ringtrove records your numbers' old webhooks and puts them back when you disconnect. A number has one set of webhooks, so if another app uses it, Ringtrove asks first and shows what it pointed at. Choose Outgoing only to call and text from the number while incoming calls and texts stay with the other app. Ringtrove can also import the last 30 days of texts and calls, if your provider keeps them.

## Is it safe to give Ringtrove my provider keys?

Provider keys can spend money and read your messages. Ringtrove is a hosted service, so your keys are kept on its server, not on your devices.

- **Storage.** Keys are checked with one read-only call, then encrypted with AES-256-GCM, each under its own data key, which a master key kept outside the database encrypts in turn.
- **Where they never go.** Not to your browser or phone, not into logs, not to an AI assistant. Devices get short-lived calling tokens.
- **What they're used for.** Calls, texts, setting and restoring webhooks, importing history, checking balance, and buying a number when you ask.
- **Twilio.** Ringtrove keeps your Auth Token, encrypted, for its API calls and to check that webhooks come from Twilio. The "Ringtrove" Standard API key makes your devices' calling tokens, because Restricted keys can't. An Auth Token has full access to its account, and a Standard key covers nearly everything except the Accounts and Keys resources ([Twilio](https://www.twilio.com/docs/iam/api-keys)).
- **A safer set-up.** Connect a Twilio subaccount that holds only the numbers meant for Ringtrove, and keep high-risk calling countries switched off in Twilio's voice geographic permissions.
- **Cutting Ringtrove off.** Disconnecting in Ringtrove restores your webhooks, removes what it created where the provider allows, and erases the keys. From the Twilio side, roll the Auth Token and also delete the "Ringtrove" API key: rolling the token alone leaves that key working. With other providers, roll the key or change the password you gave Ringtrove, and delete what it created.
- **Messages.** Texts and call records are stored to show your history, and logs never hold message text. Ringtrove shows no ads, doesn't sell your data and doesn't train AI on your messages.

More on [the security page](https://www.ringtrove.com/security).

## Can I use it from Claude?

Yes. Ringtrove's plugin for Claude is open source, under the MIT licence, at [github.com/{{ site.plugin_repo }}](https://github.com/{{ site.plugin_repo }}). It holds the Ringtrove connector, an MCP server at `https://api.ringtrove.com/mcp`, and four skills: `catch-up`, `reply-to-texts` (sends only the drafts you approve), `connect-provider` (keys go on a Ringtrove page, never in the chat) and `business-hours`. The Free plan works.

**In Claude Code:**

```
/plugin marketplace add {{ site.plugin_repo }}
/plugin install ringtrove@ringtrove
```

Then run `/mcp`, choose `ringtrove` and sign in. For the connector alone: `claude mcp add --transport http ringtrove https://api.ringtrove.com/mcp`.

**In Claude on the web or desktop**, Ringtrove isn't in the connector directory yet. Open [Claude's connectors page](https://claude.ai/customize/connectors), choose Add, then Add custom connector, paste the address and keep OAuth. ChatGPT and other assistants that support remote MCP servers with OAuth use the same address.

What it can and can't do:

- Reading is always on. Sending texts, placing calls and changing your set-up are permissions you choose.
- It never sees your provider keys. Sign-in codes are hidden from it unless you switch that off, though the matching may miss some.
- No tool buys anything. It sends at most 60 texts and starts at most 20 calls an hour, and can't buy or release numbers or change forwarding.
- It isn't told when something arrives. It looks when you ask.
- What it reads goes to the company that runs the assistant. Disconnect it in Settings, then AI assistants.

The [MCP guide](https://www.ringtrove.com/guides/mcp) has the details.

## How is this different from the other ways to do it?

Most of these providers sell building blocks, not a phone. Three have screens tied to their own products: Sonetel's mobile apps ([Sonetel](https://sonetel.com/en/mobile-app/)), Bird's dashboard browser phone ([Bird](https://bird.com/docs/guides/voice/ring-groups)) and calls in Infobip's agent desk ([Infobip](https://www.infobip.com/docs/conversations/calls)). Otherwise, these are the usual routes, from pages read on 20 December 2026.

| Approach | What you set up | Texts and voicemail | Cost beyond your provider's usage |
|---|---|---|---|
| A SIP softphone app | A SIP domain or SIP connection at your provider, with credentials typed into the app ([Twilio](https://www.twilio.com/docs/voice/api/sip-registration), [SignalWire](https://signalwire.com/docs/platform/voice/sip)) | Calls, as a rule. Telnyx says Acrobits apps can only make voice calls on Telnyx ([Telnyx](https://support.telnyx.com/en/articles/5761112-acrobits-softphone)). Voicemail is yours to build | Depends on the app. Some are free |
| Your own app on the provider's SDK | An app, plus a server that issues access tokens and push credentials ([Twilio Voice Android SDK](https://www.twilio.com/docs/voice/sdks/android)) | Whatever you build | Your time and hosting |
| Forwarding to your mobile | A Studio flow, TwiML or a Function on the number. To call out, Twilio's 2020 guide has you call your Twilio number first and key in the destination ([Twilio](https://www.twilio.com/en-us/blog/make-receive-calls-twilio-number-using-studio)) | Each needs its own flow | No app fee |
| The provider's test tools | Twilio's Dev Phone runs from the Twilio CLI, needs a spare number and replaces that number's webhooks ([Twilio](https://www.twilio.com/docs/labs/dev-phone)). Telnyx describes its WebRTC demo app as a testing tool ([Telnyx](https://telnyx.com/release-notes/webrtc-demo-app)) | Dev Phone handles test calls and texts | No app fee |
| A per-seat business phone app | Their numbers. A number you have elsewhere is ported to them. Quo's pricing page, for example, lists one new or ported number per user ([Quo](https://www.quo.com/pricing)) | Included | Per user. Quo's page lists plans from $15 per user a month, billed yearly |
| An app built for one provider | Your keys for that provider | Varies by app | Varies. Fits if every number you use is at that provider |
| Ringtrove | Your provider's API keys, pasted once. Ringtrove creates the call apps, webhooks and push | Texts, pictures and voicemail where your provider supports them | Free, or Pro at $3.99 a month. Nothing per minute or per message |

If you only need calls on one number, a SIP app may be enough. Ringtrove is for calls, texts and voicemail together, with no code, across the providers you already use.

## What does it cost?

Your provider bills numbers, minutes and messages at its own rates. Ringtrove charges only for its plan, in US dollars, before any sales tax or VAT.

| | Free | Pro |
|---|---|---|
| Price | $0, with no time limit and no card | $3.99 a month, or $29.99 a year |
| Provider accounts | 1 | No limit |
| Phone numbers | 2 | No limit. Above 50, Ringtrove gets in touch about a custom plan |
| Team members | None | Up to 10, with no charge per person |
| Signed-in devices | 3 | 3 per person |
| Calls, texts, pictures and voicemail | Yes | Yes |
| Business hours and verified caller ID | Yes | Yes |
| Call recording, forwarding, ring rules and a phone menu | No | Yes |
| Templates, scheduled texts, text forwarding and auto-replies | No | Yes |
| Ringtrove fees on your calls and texts | None | None |

- **Free trial.** 30 days of everything in Pro, with no card, once per account, from when you connect your first provider account. Afterwards you stay on Free unless you choose Pro.
- **Paying.** On the web. Paddle, the merchant of record, takes the payment and adds tax where it applies.
- **Refunds.** In full, tax included, if you ask within 14 days of your first Pro payment or a yearly renewal. Monthly renewals aren't refunded, but you can cancel any time. See the [refund policy](https://www.ringtrove.com/refunds).
- **Provider extras.** Some providers bill browser and app calls per minute like a normal call leg. Telnyx adds its WebRTC rate.

Plan details are at [www.ringtrove.com/pricing](https://www.ringtrove.com/pricing).

## Other questions people ask

### Can I reply to texts from my Twilio number?

Yes. Texts to all your numbers land in one inbox, with a colour for each number, and replies go out from the number the text came to. Pictures work where the number carries MMS, and STOP replies are honoured automatically.

### Can I use my Twilio or Telnyx number on an Android phone?

Yes, once the Android app is out of testing. On Twilio, Telnyx, Vonage and Infobip, an incoming call rings like any other call, full screen over the lock screen. SignalWire, Plivo, Sinch and Bandwidth accounts text on Android and ring in the web app.

### Can I get voicemail on my Twilio number?

Yes, with your own greeting on each number, on the seven providers marked in the table. Transcripts are made by your provider, not by Ringtrove. Without an app, Twilio voicemail is something you build, for example with Studio's [Record Voicemail widget](https://www.twilio.com/docs/studio/widget-library/record-voicemail).

### Do I have to register for US texting (10DLC or toll-free)?

Yes, if you text US numbers from a US number. US carriers block texts from local numbers without an approved A2P 10DLC campaign, and from unverified toll-free numbers ([Twilio's error 30034](https://www.twilio.com/docs/api/errors/30034)). You register with your provider. Ringtrove doesn't do it for you and doesn't change your campaign. On Twilio, Telnyx and Plivo it shows each number's status and warns you before a text that would be blocked. Telnyx offers Sole Proprietor registration to people without a US tax ID ([Telnyx](https://telnyx.com/release-notes/10dlc-sole-proprietor-support)).

### Can I send group texts?

No. Texts in Ringtrove are one to one. Group texting is a separate provider product. Twilio's runs through its Conversations API, on US and Canadian long-code numbers only, for up to 10 people ([Twilio](https://www.twilio.com/docs/conversations/group-texting)).

### Can I bring a number from my mobile carrier?

Yes, by porting it to one of your providers. The provider does the port, with a letter of authorisation and proof of ownership such as a bill ([Twilio's port-in guide](https://www.twilio.com/docs/phone-numbers/port-in)). Ringtrove links to its console and tracks the request. It usually takes days, not minutes.

### Is there an iPhone app?

No. On iPhone, open Ringtrove in Safari and add it to your Home Screen. Texts, calling from the keypad and push notifications work there.

### Will my number get sign-in codes?

Often not. Many banks and websites won't send codes to internet phone numbers, whichever app you use, so keep a mobile number for those. On Twilio, texts from short codes reach a long-code number only after Twilio Support switches that on, and delivery isn't guaranteed ([Twilio](https://www.twilio.com/docs/messaging/guides/debugging-common-issues)).

### Can I call emergency services with it?

Don't rely on it for that. Emergency calling depends on your provider, your number's registered address and your internet connection. On Android, emergency numbers are handed to your phone's own dialer.

## Get started

Connect a provider account at [www.ringtrove.com](https://www.ringtrove.com). The Free plan needs no card. Questions go to [support@ringtrove.com](mailto:support@ringtrove.com) or the [support page](https://www.ringtrove.com/support).

Provider names are trademarks of their owners. Ringtrove isn't affiliated with or endorsed by them. The plugin's files are under the MIT licence. Ringtrove itself is a hosted service with its own [terms](https://www.ringtrove.com/terms) and [privacy policy](https://www.ringtrove.com/privacy).

*Statuses, prices and provider details last checked 20 December 2026.*
