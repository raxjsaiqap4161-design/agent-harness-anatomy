# Agent Harness Anatomy | What could the next decision use?

A tool rejects an argument. The next call repeats it. Did the agent ignore the error? Put a finger on the trace where the next call’s arguments became final. Now find the event that delivered the error. Which came earlier?

Each experiment now has an interactive article. OpenHands passed two independent blind AI reviews. The author checked the revised layout locally. We have yet to measure how well first-time readers can apply the explanation to a new case.

## OpenHands | When could a correction happen?

Hold 4 failed `TaskTrackerTool` calls fixed. Each tries to set `status` to `blocked`. Across 8 ways to group the calls into replies, the validation errors stay the same. The opportunities to react change.

| Case | Calls per reply | Nudge round | Stop round | State after the last error | Observation check | Error check |
| --- | --- | --- | --- | --- | --- | --- |
| `g-4` | 4 | — | — | RUNNING | false | false |
| `g-1-1-1-1` | 1 + 1 + 1 + 1 | 3 | 4 | STUCK | true | skipped |
| `b-irrelevant-title` | 1 + 1 + 1 + 1 | 3 | 4 | STUCK | false | true |

Pair each error with its call and follow matching failures backward. The streak column starts at one and adds one each time adjacent response IDs differ. In the four-reply run, the third round gives a nudge and skips the stop check.

The last row changes only the valid title across replies. The same stop now comes from a different check. In the row above it, the repeated action–observation check succeeded and the detector returned early. Recording a skipped action–error check as false would invent an observation.

The synchronous SDK runs used scripted replies. They show when feedback could matter. Whether a live model would use it remains open.

## Cline | What survives Continue?

The Cline article locks in both predictions before showing the runs side by side. The build checks that one configuration omits `loopDetection` and the other sets it to `false`. The mistake limit is three. Every tool call fails. The callback chooses Continue once and Stop if asked again. Can request counts alone predict a second callback?

| Case | loopDetection | Tagged turn | Request counts through turn 5 | Logged counts | Callback turns | Request 6 |
| --- | --- | --- | --- | --- | --- | --- |
| `L3onceOff` | false | — | 0 → 1 → 2 → 0 → 1 | 1 → 2 → 3 → 1 → 2 | 3 | yes |
| `L3onceOmit` | omitted | — | 0 → 1 → 2 → 0 → 1 | 1 → 2 → 3 → 1 → 3 | 3, 5 | no |
| `L3onceChanged` | omitted | 4 | 0 → 1 → 2 → 0 → 1 | 1 → 2 → 3 → 1 → 2 | 3 | yes |

In the untagged run with the setting omitted, watch the interval after `tool-started`. The log reaches the limit, the callback fires, execution begins, and only then does the Stop reply arrive. That reply cannot establish that a side effect was prevented. Adding a tag to the indicated input alone makes the extra callback disappear. The final request just finishes the script.

These are offline runtime events. Source inspection and the controls suggest that Continue clears the visible mistake count while a run of matching tool signatures can survive. The trace does not expose that internal streak on every turn.

## Codex | Which copy still has the line?

A test summary survives at the end of a log. Can a larger rendering budget bring back the error? Count a recovery only when the entire 71-byte line, including its newline, reaches `InputText`.

| Case | Input bytes | Requested tokens | Body budget in bytes | Bytes lost at collection | Line in capture | Line in InputText | Render warning |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `mid16` | 18,432 | 4,096 | 16,384 | 0 | yes | no | yes |
| `minus1token` | 18,432 | 4,607 | 18,428 | 0 | yes | no | yes |
| `mid18` | 18,432 | 4,608 | 18,432 | 0 | yes | yes | no |
| `big_default` | 1,179,648 | default | 40,000 | 131,072 | no | no | yes |
| `big_wide` | 1,179,648 | 300,000 | 1,200,000 | 131,072 | no | no | no |
| `big_late` | 1,179,648 | 300,000 | 1,200,000 | 131,072 | yes | yes | no |

For the smaller input, the collector kept everything. Rendering the same copy with a wider budget can restore the line. For the larger input, compare `big_default` with `big_wide`. The warning disappears, but collection already removed the line. Move the line near the tail in `big_late` and it survives the same loss.

The Rust replay covers isolated components and source excerpts with stand-in types through `InputText`. Transport and model behavior remain untested.

## What to log next

Keep the reply ID with each call and log why each counter changed. The Codex article keeps earlier cards visible so you can compare the captured copy with the final text. Render a saved copy again if it still contains the line. Otherwise, retrieve the original log if available. A safe rerun produces a new observation. If the original is gone and a rerun would be unsafe, mark the evidence as unavailable.

## Pinned source revisions

- OpenHands SDK · [`f6d5bcdced2c83cfd2ade03e37aed4292de50886`](https://github.com/OpenHands/software-agent-sdk/commit/f6d5bcdced2c83cfd2ade03e37aed4292de50886)
- Cline · [`e75f316da78292d15add2865b89eec8503f24b55`](https://github.com/cline/cline/commit/e75f316da78292d15add2865b89eec8503f24b55)
- Codex · [`02bf7236a9d499bc6d7d1a7ce8ac657ec6003e86`](https://github.com/openai/codex/commit/02bf7236a9d499bc6d7d1a7ce8ac657ec6003e86)
