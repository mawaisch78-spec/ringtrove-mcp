---
name: connect-provider
description: Connect the user's phone provider account (Twilio, Telnyx, SignalWire, Vonage, Plivo, Sinch, Bandwidth, Bird, Infobip, Sonetel, Vapi, Bland AI or Retell AI) to Ringtrove and add its phone numbers. Use when the user wants to set up Ringtrove, connect a provider, add a number or check that a number works.
---

# Connect a phone provider

1. If the user hasn't named a provider, call `list_providers` and help them pick one that does what they need (calls, texts, voicemail). Ringtrove works with numbers the user already has at the provider.
2. Call `connect_provider` with the provider's id. It returns a private Ringtrove page and the steps to find the keys at the provider. Give the user the link and those steps.
3. The keys go on that page only. Never ask for keys, tokens or passwords in the chat. If the user pastes one anyway, tell them it isn't needed here, and suggest they replace that key at the provider, since it is now in the chat history.
4. When the user says the keys are saved, call `get_provider_accounts`. If setup steps are still open, call `finish_provider_setup`. It is safe to run again after a failure.
5. Call `list_provider_numbers` and ask which numbers to add.
6. A number marked `usedByOtherApp` is already used by another app. Explain the three choices and let the user pick: Ringtrove only (`ours`), both apps (`shared`, when `canShare` is true) or outgoing only (`outbound`, which changes nothing for incoming calls and texts). Never choose for them.
7. Call `add_numbers` with the chosen numbers and modes.
8. Offer a test: `send_test_text` sends Ringtrove's fixed test message from the new number to the user's own phone. Ask for their phone number first. The provider bills the text.

If the account has no numbers yet, `search_numbers_to_buy` shows numbers for sale with a link. The user buys one themselves; nothing here spends money.

If something stops working later, `check_provider_health` checks the keys, balance and routing, and returns a link where the user can update refused keys.
