---
title: "Decide when and how the agent searches the Knowledge Pack"
labels: [wayfinder:grilling]
parent: ../map.md
status: open
assignee:
blocked_by: []
---

# Decide when and how the agent searches the Knowledge Pack

## Question

Should the agent search the Knowledge Pack **upfront on every Caller turn** (before the LLM, no extra LLM round trip), **only when the LLM calls a `search_knowledge` tool**, or through a **router** that skips search for action turns, and which Memvid search mode does it use?

Starting points:
- User's view: Callers only ever ask about the company, so searching upfront saves time and an LLM call on most turns; but action turns such as "book me a slot at 9am" need `find_slots` / `book_slot` tool calls, where a Knowledge Pack search adds nothing.
- Upfront search costs ~10–30 ms (est.) per turn; a tool-call search costs an extra LLM round trip (≥ 0.3 s).
- Memvid's built-in "hybrid" mode only re-ranks lexical (BM25) hits by vector score; the Memvid research recommends running lexical and vector searches separately and fusing them ourselves (e.g. reciprocal rank fusion), and notes a bug that can drop exact keyword matches (#265). See [Memvid research](05-memvid.md).
- Also decide: what is searched (the raw STT text of the turn, or a rewrite with conversation context), how many chunks and tokens go into the prompt (prefill cost against the latency budget), and what the agent says when nothing relevant is found.
