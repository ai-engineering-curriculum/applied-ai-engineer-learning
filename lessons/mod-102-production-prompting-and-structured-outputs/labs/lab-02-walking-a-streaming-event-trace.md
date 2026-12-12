# lab-02: Walking a Streaming Event Trace

**Estimated effort:** 45–60 minutes
**Covers:** [chapter 03 — Streaming and Cancellation, End to End](../03-streaming-and-cancellation.md), especially §"Streaming a schema-safe output" and §"Mid-stream tool calls"

## Objective

Build the reflex of reading a provider streaming event trace correctly: identify lifecycle events, accumulate per-tool-call arguments keyed by id, know exactly which positions in the trace are safe to parse JSON and which are not, and mark the point at which an upstream cancel must fire. You will drive a small simulator against a fixed Anthropic-style event trace. No API key or network is required — the simulator emits pre-recorded events from a fixture file.

This drill is deliberately narrow: no backend, no browser, no SSE. It cements the parsing-side reflex that [exercise-03](../exercises/exercise-03-streaming-with-cancellation-end-to-end.md) later wires into a real end-to-end streaming surface.

## Prerequisites

- You have read [chapter 03](../03-streaming-and-cancellation.md), especially §"Hop 1 — Provider event stream," §"Streaming a schema-safe output," and §"Mid-stream tool calls."
- Python 3.10+ on `PATH`. No external packages are required.
- ~45 minutes.

## Expected outputs

- A directory `~/mod-102-lab-02/` with:
  - `events.jsonl` — the fixture event trace (you will paste it).
  - `walk.py` — the walker (you will write it).
  - `notes.md` — your answers to the three reading-comprehension questions at the end.

## Step 1 — Create the workspace

```bash
mkdir -p ~/mod-102-lab-02
cd ~/mod-102-lab-02
```

## Step 2 — Paste the fixture trace

Create `events.jsonl` with the content below. It is a simplified, Anthropic-shaped event stream for a single assistant turn that:

1. Emits a short text preamble.
2. Starts **two** tool calls concurrently (indices `1` and `2`), interleaving their argument deltas.
3. Finishes both tool calls cleanly, then ends the message.

```jsonl
{"type":"message_start","message":{"id":"msg_01abc","role":"assistant"}}
{"type":"content_block_start","index":0,"content_block":{"type":"text","text":""}}
{"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":"I'll look that up"}}
{"type":"content_block_delta","index":0,"delta":{"type":"text_delta","text":" for you."}}
{"type":"content_block_stop","index":0}
{"type":"content_block_start","index":1,"content_block":{"type":"tool_use","id":"toolu_01xyz","name":"lookup_policy","input":{}}}
{"type":"content_block_start","index":2,"content_block":{"type":"tool_use","id":"toolu_02pqr","name":"lookup_ticket_history","input":{}}}
{"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":"{\"topic\""}}
{"type":"content_block_delta","index":2,"delta":{"type":"input_json_delta","partial_json":"{\"ticket_id\""}}
{"type":"content_block_delta","index":1,"delta":{"type":"input_json_delta","partial_json":":\"refund_policy\"}"}}
{"type":"content_block_stop","index":1}
{"type":"content_block_delta","index":2,"delta":{"type":"input_json_delta","partial_json":":\"T-98213\"}"}}
{"type":"content_block_stop","index":2}
{"type":"message_delta","delta":{"stop_reason":"tool_use"}}
{"type":"message_stop"}
```

**Important:** the two tool calls' argument deltas are *interleaved*. A walker that concatenates all `input_json_delta.partial_json` values into one buffer will silently glue arguments from different tool calls together and corrupt both.

## Step 3 — Write the walker skeleton

Create `walk.py`. It reads the events, maintains per-index state, and prints a structured log of what happened — including a *safety flag* saying whether JSON-parsing would succeed at each position.

```python
# walk.py
import json
import sys


def try_parse(fragment: str) -> tuple[bool, object | None, str | None]:
    """Attempt json.loads; return (ok, value, err_msg)."""
    try:
        return True, json.loads(fragment), None
    except json.JSONDecodeError as e:
        return False, None, str(e).split(":")[0]  # terse


def walk(path: str) -> None:
    # Per-index accumulators. Key = content_block index (int).
    tool_accum: dict[int, dict] = {}      # index -> {"id","name","buffer"}
    text_buffer = []

    with open(path) as f:
        for line_num, line in enumerate(f, 1):
            event = json.loads(line)
            etype = event["type"]

            if etype == "message_start":
                print(f"L{line_num:02d} message_start           -> start of turn")

            elif etype == "content_block_start":
                idx = event["index"]
                block = event["content_block"]
                if block["type"] == "tool_use":
                    tool_accum[idx] = {
                        "id": block["id"],
                        "name": block["name"],
                        "buffer": "",
                    }
                    print(f"L{line_num:02d} tool_use START idx={idx} id={block['id']} name={block['name']}")
                else:
                    print(f"L{line_num:02d} text START           idx={idx}")

            elif etype == "content_block_delta":
                idx = event["index"]
                delta = event["delta"]
                if delta["type"] == "text_delta":
                    text_buffer.append(delta["text"])
                    print(f"L{line_num:02d} text delta           idx={idx} +{delta['text']!r}")
                elif delta["type"] == "input_json_delta":
                    tool_accum[idx]["buffer"] += delta["partial_json"]
                    buf = tool_accum[idx]["buffer"]
                    ok, _val, err = try_parse(buf)
                    status = "PARSES" if ok else f"not-yet ({err})"
                    print(f"L{line_num:02d} tool JSON delta      idx={idx} buf={buf!r:40s} -> {status}")

            elif etype == "content_block_stop":
                idx = event["index"]
                if idx in tool_accum:
                    buf = tool_accum[idx]["buffer"]
                    ok, val, err = try_parse(buf)
                    if not ok:
                        print(f"L{line_num:02d} tool_use STOP  idx={idx} -> **PARSE FAILED** ({err})")
                        print(f"     (do NOT dispatch — the stream is malformed)")
                    else:
                        tool_accum[idx]["parsed"] = val
                        print(f"L{line_num:02d} tool_use STOP  idx={idx} -> parse OK: {val}")
                        print(f"     (this is the first position at which dispatching this tool is safe)")
                else:
                    print(f"L{line_num:02d} text STOP            idx={idx}")

            elif etype == "message_delta":
                stop_reason = event["delta"].get("stop_reason")
                print(f"L{line_num:02d} message_delta        stop_reason={stop_reason}")

            elif etype == "message_stop":
                print(f"L{line_num:02d} message_stop         -> turn ended cleanly")

    print()
    print("=== FINAL STATE ===")
    print(f"text: {''.join(text_buffer)!r}")
    for idx, state in sorted(tool_accum.items()):
        parsed = state.get("parsed", "<unparsed>")
        print(f"tool idx={idx} id={state['id']} name={state['name']} args={parsed}")


if __name__ == "__main__":
    walk(sys.argv[1] if len(sys.argv) > 1 else "events.jsonl")
```

Run it:

```bash
python walk.py events.jsonl
```

Expected output shape (one line per event, your formatting may differ slightly):

```
L01 message_start           -> start of turn
L02 text START           idx=0
L03 text delta           idx=0 +"I'll look that up"
L04 text delta           idx=0 +' for you.'
L05 text STOP            idx=0
L06 tool_use START idx=1 id=toolu_01xyz name=lookup_policy
L07 tool_use START idx=2 id=toolu_02pqr name=lookup_ticket_history
L08 tool JSON delta      idx=1 buf='{"topic"'                                 -> not-yet (Expecting)
L09 tool JSON delta      idx=2 buf='{"ticket_id"'                             -> not-yet (Expecting)
L10 tool JSON delta      idx=1 buf='{"topic":"refund_policy"}'                -> PARSES
L11 tool_use STOP  idx=1 -> parse OK: {'topic': 'refund_policy'}
     (this is the first position at which dispatching this tool is safe)
L12 tool JSON delta      idx=2 buf='{"ticket_id":"T-98213"}'                  -> PARSES
L13 tool_use STOP  idx=2 -> parse OK: {'ticket_id': 'T-98213'}
     (this is the first position at which dispatching this tool is safe)
L14 message_delta        stop_reason=tool_use
L15 message_stop         -> turn ended cleanly

=== FINAL STATE ===
text: "I'll look that up for you."
tool idx=1 id=toolu_01xyz name=lookup_policy args={'topic': 'refund_policy'}
tool idx=2 id=toolu_02pqr name=lookup_ticket_history args={'ticket_id': 'T-98213'}
```

**Checkpoint 1:** Each delta line prints either `not-yet` (while the buffer is still partial JSON) or `PARSES` once the final delta closes the object. If either tool's final buffer does *not* say `PARSES`, you have an accumulation bug — most commonly, both tools' deltas are being appended to the same buffer. Re-read the `content_block_delta` branch and confirm you are indexing by `event["index"]`, not by a single global.

## Step 4 — Deliberately break it

Now reproduce the classic mistake: one buffer, not per-index. Comment out the per-index accumulation logic and replace it with a single global buffer. In `walk.py`, change the `input_json_delta` branch to:

```python
elif delta["type"] == "input_json_delta":
    # BROKEN: one shared buffer across all tool calls
    tool_accum.setdefault("GLOBAL", {"buffer": ""})
    tool_accum["GLOBAL"]["buffer"] += delta["partial_json"]
    buf = tool_accum["GLOBAL"]["buffer"]
    ok, _val, err = try_parse(buf)
    status = "PARSES" if ok else f"not-yet ({err})"
    print(f"L{line_num:02d} tool JSON delta      BROKEN buf={buf!r:50s} -> {status}")
```

Re-run. What you should see is the buffer grow into a mangled interleave:

```
BROKEN buf='{"topic"'
BROKEN buf='{"topic"{"ticket_id"'
BROKEN buf='{"topic"{"ticket_id":"refund_policy"}'
BROKEN buf='{"topic"{"ticket_id":"refund_policy"}:"T-98213"}'
```

None of those is valid JSON. The "broken" buffer never reaches `PARSES`. This is the textbook symptom of forgetting to index tool-call accumulation by id — chapter 03 §"Mid-stream tool calls," failure mode 2.

**Revert the breakage before continuing** — restore the per-index accumulator.

## Step 5 — Mark the cancellation points

Open `notes.md` and answer these three questions in two to four sentences each. Base every answer on the trace you just walked.

```markdown
# mod-102 lab-02 — walking the trace

## Q1 — Where is `json.loads` guaranteed safe on this trace?

For each tool call, give the line number (`Lxx`) at which parsing becomes safe,
and the reason.

## Q2 — Where would an upstream cancel land?

Suppose the user clicks "stop" exactly between lines L08 and L09. What is the
sequence of actions the backend must take so that:

- the UI transitions to "cancelled" within 100 ms,
- the provider stops billing further tokens on this turn,
- no partially-parsed tool call is dispatched by mistake?

(Reference chapter 03 §"Cancellation, all the way through" — the five numbered
steps.)

## Q3 — What changes if this is an OpenAI-shaped stream?

The fixture is Anthropic-shaped (typed `content_block_start` / `stop` events
with `input_json_delta`). OpenAI Chat Completions streams tool-call arguments
as accumulating string chunks indexed by `delta.tool_calls[].index`. Name:

- which part of your walker you'd change,
- which part would stay the same,
- which end-of-tool-call signal you'd watch for (chapter 03 §"Hop 1 — Provider
  event stream").
```

**Checkpoint 2:** your Q1 answer names `L11` and `L13` (the `content_block_stop` events for indices 1 and 2) as the first safe parse positions, not any earlier delta line, no matter how complete the intermediate buffer *looks*. The lesson: parse on the explicit *done* event, not on the fact that `json.loads` happens to succeed on an intermediate delta. A model can emit a partial that momentarily looks complete — do not rely on it.

## Step 6 — Add a third concurrent tool call (stretch)

Edit `events.jsonl` to add an **index 3** tool call that starts after indices 1 and 2 and whose delta events are interleaved with both. Re-run `walk.py`. Confirm the walker still prints three correctly-parsed tool calls in `FINAL STATE`. If it doesn't, the per-index accumulator has a subtle off-by-one — fix it.

(Optional: inject a malformed closing delta into one of the tool calls — e.g. truncate the final `}` — and confirm the walker prints `**PARSE FAILED**` at the `content_block_stop` and declines to dispatch. This is the positive form of chapter 03's "only parse on the done event" rule: when the done event arrives and the buffer still doesn't parse, that is an error signal, not a reason to guess.)

## Checkpoint (lab-level)

You are done when all of the following hold:

1. `walk.py` produces per-index parse statuses: `not-yet` on every intermediate buffer, `PARSES` only on the buffers that end a tool call.
2. You reproduced the one-buffer bug in Step 4, saw the mangled interleave, and reverted it.
3. `notes.md` answers Q1 with line numbers (not with "around the middle"), Q2 with a five-step cancel path, and Q3 with a provider-specific comparison.
4. If you did the stretch, a third concurrent tool call is accumulated and parsed correctly without touching the tool-call loop.

If all four hold, you have the parsing-side reflex the chapter asks for. When you later wire the end-to-end streaming surface in exercise-03, the "where do I parse" and "what do I cancel" decisions should be automatic.

## Common failure modes to watch in your own run

- **Parsing on every delta "just in case."** The accidental success on `{"topic":"refund_policy"}` tempts you to dispatch early. Do not. The explicit `content_block_stop` is the contract; chapter 03 names this directly.
- **Treating `event["index"]` as an opaque label.** It is the id you accumulate against. If you use `event.get("id")` or `content_block.get("id")` instead, you'll find `content_block_delta` events don't carry an id at all — only `index`.
- **Blanking the UI on cancel.** The partial text the user already saw ("I'll look that up for you.") must stay visible. Cancel is not a "clear screen" signal; it is a "stop generating" signal with a visual affordance that the stream was interrupted.
- **Testing against a real provider for this drill.** You do not need one. The whole point is to isolate the parsing reflex from network variability; add the network back in exercise-03.
