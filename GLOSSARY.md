# Edge Voice Receptionist

An on-premise device that answers phone calls to a company's SIM and serves **Callers** on behalf of that one company, handing over to a **Receptionist** when needed.

## Language

### People

**Caller**:
The person who phoned the company's number and is speaking with the agent.
_Avoid_: Customer, user, client

**Receptionist**:
A human staff member of the company who receives **Alerts** and takes **Handovers**.
_Avoid_: Operator, agent, admin

### Knowledge

**Knowledge Pack**:
The company's Memvid `.mv2` file holding everything the agent may say about the company; rebuilt when company information changes.
_Avoid_: Memory file, database, KB

### Actions

**Booking**:
A claim on a time slot with the company that a **Caller** can create, change, or cancel; covers what a given company may call a reservation, appointment, or schedule.
_Avoid_: Reservation, appointment (as distinct concepts)

**Booking Reference**:
A short number the agent reads out when a **Booking** is confirmed; quoting it later lets a **Caller** change or cancel that **Booking** from any phone.
_Avoid_: Booking ID, secret ID, confirmation code

**Integration**:
A tool or MCP server, local or owned by the company, that the agent calls to act on the company's systems (e.g. to make a **Booking**).
_Avoid_: Plugin, connector

### Turn-taking

**Backchannel**:
A short sound or word ("hmm", "okay", "uh-huh") that signals listening, not a bid for the turn; from the **Caller** it does not stop the agent.
_Avoid_: Filler, interruption

**Hold Request**:
A **Caller** utterance ("wait", "one sec") asking the agent to pause and wait silently until they return.
_Avoid_: Pause, interruption

**Barge-in**:
A **Caller** utterance that takes the turn (a new question or a correction), stopping the agent mid-reply.
_Avoid_: Interruption (when meaning any overlap)

### Escalation

**Handover**:
Transfer of the live call from the agent to a **Receptionist**.
_Avoid_: Escalation, transfer (alone)

**Alert**:
A notification to a **Receptionist** that does not move the call.
_Avoid_: Notification, ping

### Deployment

**Deployment**:
One device configured for one company: its SIM, **Knowledge Pack**, **Integrations**, and persona.
_Avoid_: Tenant, instance
