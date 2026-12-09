---
title: "Define the Integration contract: MCP tool shapes for Booking and the built-in calendar"
labels: [wayfinder:grilling]
parent: ../map.md
status: closed
assignee: ShrivasNadiger
blocked_by: []
---

# Define the Integration contract: MCP tool shapes for Booking and the built-in calendar

## Question

What MCP tools (names, inputs, outputs, errors) make up the Booking interface every Integration must offer; what does the built-in local calendar store; how does a Deployment register and authenticate a company's own MCP server; and when must the agent read back and confirm before acting?

## Resolution

_Grilled with the user, 2026-12-09._

**Contract: six Booking tools, fixed names, flat arguments; availability is the Integration's truth; every write is read back and confirmed.**

1. **Tools** (every Booking Integration):
   - `list_services()` → `[{id, name, duration_min, description}]`
   - `find_slots(service_id, date_from, date_to, staff_id?)` → up to N free slots
   - `find_bookings(phone, name?)` or `find_bookings(reference)` → the Caller's upcoming Bookings
   - `create_booking(service_id, start, caller_name, caller_phone, notes?, idempotency_key)` → Booking, including its **Booking Reference**
   - `reschedule_booking(booking_id, new_start, idempotency_key)` → Booking
   - `cancel_booking(booking_id, idempotency_key)` → Booking with `status: cancelled`

   Staff are an optional filter only. No waitlists or holds.
2. **Booking shape**: `{id, reference, service_id, service_name, staff_id?, start, end, caller_name, caller_phone, notes, status: confirmed|cancelled}`. Times are ISO 8601 with offset (`+05:30`). The core injects today's date and weekday into the prompt; the LLM resolves relative dates and the Integration never parses natural language. Notes are ≤ ~200 characters and never hold symptoms or medical detail.
3. **Availability**: the agent only offers slots that `find_slots` returned, at most 3 at a time by voice. It never reasons about opening hours itself. If the Caller's asked-for time isn't free, the agent offers up to 3 nearby slots. If the Caller declines them all, the agent raises an **Alert** ("Slot request: name, phone, wanted time, service") and tells the Caller staff will call back.
4. **No holds**: writes are atomic and idempotent (the core generates the `idempotency_key` per confirmed action). If a slot is lost between offer and confirm, the write fails with `SLOT_UNAVAILABLE` plus up to 3 nearby alternatives.
5. **Errors**: a fixed set of codes, each with an agent behaviour:
   - `SLOT_UNAVAILABLE`: offer the alternatives
   - `NOT_FOUND`, `INVALID_INPUT`: re-ask the Caller
   - `POLICY_VIOLATION`: say why using the Integration's message, plus an Alert
   - `UNAVAILABLE`: take a message plus a high-priority Alert

   Timeouts: filler speech from ~1 s; at 5 s the call is treated as `UNAVAILABLE`. A timed-out write is retried at most once, which is safe because of the idempotency key.
6. **Read back and confirm**: before every write (create, reschedule, cancel), never before a read. The read-back covers service, weekday plus date, 12-hour time, name (spelled back if the Caller spelled it) and phone in groups ("98450 12345"). It needs an explicit "yes". A Barge-in during the read-back means not confirmed, and the read-back comes back after any correction.
7. **Booking Reference and identity**: on confirmation the agent reads a six-figure Booking Reference twice, in groups ("4 8 2, 9 1 7"). To change or cancel, the Caller passes with **either** (a) the Booking Reference alone, from any phone, **or** (b) the phone number on the Booking (exact match; caller ID pre-fills it but the agent confirms it) plus a roughly matching name. No PIN or OTP (no SMS from the device under TRAI 2026). Every reschedule or cancel raises an Alert.
8. **One Booking Integration per Deployment**: the built-in calendar *or* the company's own MCP server, never both.
9. **Company MCP servers**:
   - *Tools*: all of the server's tools are exposed to the agent. It must cover the Booking roles. At **Test connection** the admin matches each of our six roles to a company tool by name; exact names auto-match, and the agent always sees our six names. Only names are mapped: inputs, outputs and error codes must fit the contract, otherwise a small adapter MCP server is written (by the company or by us at setup). There is no field-mapping UI.
   - *Required roles*: **list services, find slots, create**. **Find bookings, reschedule, cancel** are optional; if one is missing, the agent takes a message plus an Alert ("Cancel request: name, ref…").
   - *Extra tools*: any tool not marked MCP `readOnlyHint` is treated as a write and gets the same read-back and "yes". The admin can switch individual extra tools off. The UI warns at more than ~15 tools in total (small-model accuracy).
10. **Registration and authentication**:
    - The admin enters the server URL (streamable HTTP; HTTPS unless on the LAN) and a static bearer token/key, stored encrypted on the device.
    - **Test connection** checks the required roles, lists the extra tools and makes one `list_services` call.
    - On a pass, the new Integration is activated between calls, never mid-call, and the previous one is kept for roll-back.
    - OAuth is deferred.
11. **Built-in calendar**: a local stdio MCP server on the device that implements all six tools. It stores the following, all edited by staff in the Receptionist console:
    - Services: name, duration, gap after, optional price to say aloud
    - Staff (optional): services offered, working hours
    - Opening hours: weekly hours plus closed dates
    - Booking rules: minimum notice, how far ahead, cancel/reschedule cutoff (past it, `POLICY_VIOLATION`)
    - Bookings, with their Booking Reference

    One Booking per staff member per slot, or per business if there are no staff.

Glossary: added **Booking Reference**.
