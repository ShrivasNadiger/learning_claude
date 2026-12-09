---
title: "Design turn-taking: Backchannel, Hold Request and Barge-in handling, and the voice framework"
labels: [wayfinder:grilling]
parent: ../map.md
status: open
assignee:
blocked_by: [06, 07, 09]
---

# Design turn-taking: Backchannel, Hold Request and Barge-in handling, and the voice framework

## Question

Which framework does the spec adopt, and how exactly does the pipeline classify and react to Backchannel, Hold Request and Barge-in, and cover silence during tool calls and retrieval?

_Context from the speech-pipeline decision: turn-taking lives inside the **Voice Engine**, which emits Caller text and turn events (end of turn, Barge-in, Hold Request, resumed) to the agent core and takes reply text plus cancel. The STT slot must stream partial text for the keyword rules._
