# Agent Harness Anatomy
## What could the next decision actually use?

*A technical companion to three controlled experiments in OpenHands, Cline, and Codex.*

A tool rejects an argument. The next call repeats it.

Did the model ignore the error?

Before answering, find the event that fixed the arguments for the next call.
Then find the event that delivered the error.
Which happened first?

That question leads to three distinct places where an agent can lose an opportunity to correct itself.

## 1. Executive Technical Brief

### Decision → State → Observation

An agent harness schedules tool calls, maintains execution state, and prepares results for subsequent model requests.
Each responsibility introduces a different failure mode.

| Layer | Diagnostic question | Evidence to inspect |
| --- | --- | --- |
| **Decision** | Could feedback still change the next action? | Response IDs, call IDs, execution order |
| **State** | What survived the last intervention? | Counter updates, callbacks, tool entry |
| **Observation** | Which copy still contains the evidence? | Byte ranges, retained output, rendered text |

These are independent experiments against three different implementations.
The sequence describes a debugging method.

### Episode 1 — OpenHands and the opportunity to react

Four calls submit the same invalid status to `TaskTrackerTool`.
The experiment varies how the model groups those calls into replies.

| Calls per reply | Nudge round | Stop round | State after the fourth failure |
| --- | --- | --- | --- |
| 4 | — | — | `RUNNING` |
| 1 + 1 + 1 + 1 | 3 | 4 | `STUCK` |

The validation errors remain the same.
The detector counts rounds across response boundaries.

Four calls in one reply can consume four tool executions before another model decision occurs.
A better error message cannot change arguments that the model has already supplied.

One additional control changes only a valid title across replies.
The detector still stops on round four, but a different check triggers the stop.

That distinction matters when instrumenting early returns.
A skipped check has no observed Boolean result.

**Measured in controlled offline runs.** The synchronous SDK executed scripted replies across eight grouping cases.
Whether a live model would use the available feedback remains an open question.

## 2. Engineering Deep-Dive Cards

### Episode 2 — Cline | What survives Continue?

**Prediction.** If Continue clears all failure-related state, two more failures should leave a mistake limit of three out of reach.

The experiment runs the SDK loop with a scripted model and a synthetic failing tool.
The callback chooses Continue the first time and Stop the second time.

#### First, distinguish an omitted property from an explicit value

| SDK input | `Object.hasOwn(execution, "loopDetection")` | Tested |
| --- | --- | --- |
| `absent` | `false` | Yes |
| `false` | `true` | Yes |
| `null` | `true` | No |

The test runner uses `null` as a sentinel for omission.
It leaves the property out of the object it passes to the SDK.
Passing a literal `null` would require a separate experiment.

#### Same visible counts, different outcomes

| `loopDetection` | Changed input | Request counts through turn 5 | Logged counts | Callback turns | Request 6 |
| --- | --- | --- | --- | --- | --- |
| `false` | None | 0 → 1 → 2 → 0 → 1 | 1 → 2 → 3 → 1 → 2 | 3 | Yes |
| `absent` | None | 0 → 1 → 2 → 0 → 1 | 1 → 2 → 3 → 1 → 3 | 3, 5 | No |
| `absent` | Turn 4 only | 0 → 1 → 2 → 0 → 1 | 1 → 2 → 3 → 1 → 2 | 3 | Yes |

`request.count` records the value at request time.
`log.count` records a later update during error handling.

The first two traces match event for event through `#37`.
At `#38`, the explicit `false` case enters the tool.
The omitted case reports five consecutive identical calls.

#### Read the cancellation sequence carefully

The omitted case ends with these events, indexed from zero.

```text
#36  request       count = 1
#37  tool-started
#38  error         five consecutive identical calls
#39  log           count = 3
#40  limit
#41  callback      ask whether to continue
#42  execute       aborted = false
#43  reply         action = stop
#44  run-finished  aborted
```

**The critical ordering is `#41 ask → #42 execute → #43 Stop`.**

The run records five tool entries and four completion notifications.
The SDK sends no sixth model request.

The trace establishes that execution began before the Stop reply arrived.
It contains no external commit receipt, cancellation acknowledgment, or rollback record.

#### Challenge the mechanism

Keep `loopDetection` absent.
Add `tag: "B"` only to the fourth tool input.
Restore the original input on turn five and keep the failure message unchanged.

The second callback disappears. The SDK sends request six.

**Source-based interpretation.** Continue clears `errorCount` while the history of matching call signatures can survive.
The repeated-call check can then use `forceAtLimit` to raise the count to the limit.
The traces do not expose the internal signature streak on every turn.

**Engineering recommendation.** Specify what Continue resets and what Stop guarantees.
Keep a separate limit on total work. A change in arguments alone provides little evidence of progress.

### Episode 3 — Codex | When the warning disappears

A test log ends with `1 failed`.
The summary survives. The line explaining the failure disappears.

The experiment tracks one complete 71-byte error line, including its final LF, through two stages.

```text
Original output → HeadTailBuffer → Captured copy → Text rendering → InputText
```

#### A larger budget can work

For an 18,432-byte ASCII log, collection retains every byte.

| Case | Requested tokens | Body budget | Complete line in `InputText` | Render warning |
| --- | ---: | ---: | --- | --- |
| `mid16` | 4,096 | 16,384 B | No | Yes |
| `minus1token` | 4,607 | 18,428 B | No | Yes |
| `mid18` | 4,608 | 18,432 B | Yes | No |

In `mid16`, rendering omits `[8192, 10240)`.
The target occupies `[9216, 9287)`, entirely inside that gap.

In `minus1token`, the key name and final LF survive.
The first two bytes of the line disappear. A keyword search would pass.

The incomplete reply even occupies 100 more bytes than the complete reply.
Headers and truncation markers contribute to serialized length.

#### A larger budget can also silence the warning and recover nothing

Now take a 1,179,648-byte log and a collector that retains 1 MiB of original output.

| Case | Body budget | Collection loss | Line in capture | Line in `InputText` | Render warning |
| --- | ---: | ---: | --- | --- | --- |
| `big_default` | 40,000 B | 131,072 B | No | No | Yes |
| `big_wide` | 1,200,000 B | 131,072 B | No | No | No |
| `big_late` | 1,200,000 B | 131,072 B | Yes | Yes | No |

`big_default` and `big_wide` share the same original input and captured copy.
Collection has already discarded `[524288, 655360)`.

The wider request gives the renderer enough room for the entire captured copy.
The renderer has no reason to emit `Warning: truncated output`.

**The warning disappears. The missing 128 KiB stay missing.**

`big_late` moves the same error block toward the tail.
The collector loses exactly as many bytes, yet the complete error line survives.

**Measured in controlled offline runs.** Native Rust replay covered isolated components and source excerpts with stand-in types through `InputText`.
The experiment did not exercise the complete agent, network transport, or model.

#### Q7 — The ephemeral source and the recovery boundary

Suppose collection discarded the target bytes.
The temporary PTY has closed. No disk log or independent recording exists.
Running the command again would change external state.

What can an investigator recover?

| Available evidence | Next action | Defensible claim |
| --- | --- | --- |
| The capture contains the line | Render it again | Recovered evidence from the same run |
| Only the original log contains it | Retrieve that log | Recovered original evidence |
| The original is gone and replay is safe | Run a narrower experiment | Obtained a new observation |
| The original is gone and replay is unsafe | Record the evidence loss | The original cause remains unconfirmed |

Under the stated assumptions, the missing bytes are **unrecoverable from this run**.
An independent recording would change that conclusion.

This is a conditional engineering exercise. No destructive incident replay took place.

## 3. Show HN / GitHub FAQ

### 1. Why use a synthetic TestLLM instead of live production traces?

A scripted model makes it possible to hold the proposed calls fixed while changing one runtime condition.
A live model could change its arguments, timing, and stopping behavior between trials.

Production traces would help estimate prevalence and impact.
These experiments establish specific behaviors under controlled inputs. They provide no production failure rate.

### 2. Isn't this just reading source code?

Source inspection suggests a mechanism. Execution gives that mechanism a chance to be wrong.

The Cline traces identify the first divergent event.
The Codex replay checks which exact bytes survive each stage.
The internal signature history remains an inference because the experiment never sampled it directly.

### 3. What if the tool has side effects?

The fifth Cline execution begins before the Stop reply arrives.
An external operation could have its own commit point anywhere after entry.

I would require authorization immediately before irreversible work, use a stable idempotency key, and query uncertain outcomes before retrying.
Where compensation is possible, I would record its outcome separately.
The experiment tested none of those protections.

### 4. Why not just increase token budgets?

That works for `mid18`. It fails for `big_wide`.

The useful question is whether the renderer still has the bytes.
If collection discarded them, a larger rendering budget can only expose more of the surviving copy.

The reported token budgets describe the tested conversion policy for synthetic ASCII inputs.
They establish no universal tokenizer ratio.

### 5. Can a model bypass loop detection by changing one argument?

One controlled input change prevented the second callback in this experiment.
That result says little about arbitrary arguments, semantic equivalence, or unlimited retries.

I would enforce independent limits on calls, elapsed time, and cost.
A repetition detector and a resource budget answer different questions.

### 6. Have you proved that a production Codex agent sends incomplete evidence to the model?

No. The last verified boundary here is `InputText`.

The next experiment should follow a uniquely identifiable synthetic line from process output through the production collector, renderer, and serialized outbound request.
Record a run ID, byte counts, content hashes, and missing ranges at each stage.

If the outbound request preserves the line, the component result needs a narrower interpretation.
If the line disappears, the first missing copy identifies where to investigate.

Transport, server receipt, and model comprehension would still require separate evidence.

---

## Source Revisions

The experiments refer to pinned upstream revisions. Later releases may behave differently.

- [OpenHands SDK · `f6d5bcd`](https://github.com/OpenHands/software-agent-sdk/commit/f6d5bcdced2c83cfd2ade03e37aed4292de50886)
- [Cline · `e75f316`](https://github.com/cline/cline/commit/e75f316da78292d15add2865b89eec8503f24b55)
- [Codex · `02bf723`](https://github.com/openai/codex/commit/02bf7236a9d499bc6d7d1a7ce8ac657ec6003e86)

## A debugging rule worth keeping

Before changing a retry policy, write down the next event you expect to see.

Find the last decision that could change.
Identify the state that survived.
Locate the last complete copy of the evidence.

Then change one condition and look for the earliest event that proves your prediction wrong.