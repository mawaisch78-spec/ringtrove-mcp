---
name: business-hours
description: Change when the user's Ringtrove numbers ring, switch do not disturb on or off, and set automatic text replies to missed or after-hours calls. Use when the user wants to change office hours, stop calls at night or on weekends, go on holiday, or text callers back automatically.
---

# Business hours, do not disturb and auto-replies

1. Call `get_overview` to see the user's numbers. If there is more than one, ask which number to change.
2. Call `get_number_settings` to read the current hours, time zone, ring time and auto-replies.
3. Say the change back before making it: the number, the days and times, the time zone, and the exact wording of any auto-reply. Make it once the user agrees.
4. Make the change:
   - **Business hours:** `set_business_hours` with the `numberId`, an IANA `timeZone` such as `Europe/London`, and `week` with any of `sun` to `sat`. Each day is a list of `{ "start": "HH:MM", "end": "HH:MM" }` blocks, and `"24:00"` means midnight at the end of the day. Days left out keep their hours, and an empty list closes that day.
   - **Do not disturb for a while:** `update_number` with `dndUntil` as a UTC time. Send `null` to switch it off.
   - **Auto-replies:** `set_auto_reply` with any of `missed`, `afterHours` and `dnd`, each `{ "on": true, "text": "..." }`. Parts left out stay as they are.
5. Read back what is set now, from the tool's answer.

## Things to keep in mind

- An auto-reply is a text sent to whoever called. The provider bills each one.
- Holidays, call forwarding and text forwarding can't be changed here. `get_number_settings` returns links where the user changes them in Ringtrove.
- Times are local to the number's time zone. Check it with the user when they say "9 to 5" and the number's time zone is not theirs.
