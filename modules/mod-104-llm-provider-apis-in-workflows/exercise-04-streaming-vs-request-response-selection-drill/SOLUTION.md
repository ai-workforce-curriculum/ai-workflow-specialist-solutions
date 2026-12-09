# Exercise 04 — Streaming vs Request/Response Selection Drill (Solution)

> Pick the transport mode that matches the step's role in the workflow. Streaming is a UX feature,
> not a performance feature. Request/response is the default for anything another step depends on.

## Overview

An AI Workflow Specialist wires LLM calls into business processes. Each step has a consumer:
sometimes a human looking at a chat panel, sometimes the next automation step, sometimes a
retry wrapper. The transport mode (streaming vs request/response) changes how you aggregate
output, how you handle errors, and how you account for cost.

This drill produces a one-page rubric and applies it to 6-8 realistic scenarios. The output is
a reusable decision table your team can paste into an ADR or a platform runbook.

---

## 1. Streaming vs request/response at the API level

### 1.1 Request/response (default)

One HTTP call, one JSON body back. The server computes the entire completion, counts tokens,
and returns a single object including `usage`. Retry semantics are trivial: resend the same
payload with the same idempotency key.

- OpenAI Responses: `POST /v1/responses` returns a `Response` object with `output`, `usage`,
  `status`.
- Anthropic Messages: `POST /v1/messages` returns a `Message` object with `content`,
  `stop_reason`, `usage`.

### 1.2 Streaming

Same endpoint, `stream=true`. The server opens a chunked / Server-Sent Events (SSE) response
and emits typed events as tokens or content blocks are produced. The client aggregates events
until it sees a terminal event, then has the full result and usage.

- OpenAI Responses streaming: events include `response.created`, `response.output_text.delta`,
  `response.output_text.done`, `response.completed`, plus tool-call-specific deltas.
- Anthropic Messages streaming: events include `message_start`, `content_block_start`,
  `content_block_delta`, `content_block_stop`, `message_delta`, `message_stop`.

### 1.3 Key invariant

Streaming does not reduce total tokens or total cost. It reduces time-to-first-token (TTFT)
for a human watcher. If no human is watching live, streaming only buys you complexity.

---

## 2. Decision axes (the rubric)

Score each step on these six axes. If an axis pushes toward streaming, mark `S`. If toward
request/response, mark `R`. Majority rules, with the default rule (Section 3) as tiebreaker.

| Axis | Streaming (S) when... | Request/response (R) when... |
|------|-----------------------|------------------------------|
| **user-visibility** | A human watches tokens appear live in a UI | Output is consumed by code, a DB, another LLM step, or a batch job |
| **latency-perception** | Full completion is long (> ~2s) and TTFT matters to UX | Completion is short, or user already waiting on a spinner is fine |
| **downstream dependency** | Downstream can act on partial output (rare: typewriter UI, voice TTS) | Downstream needs the whole output (structured JSON, plan, classification) |
| **tool-call interleaving** | You want to react to tool calls as they stream (agent loops, voice) | You want one atomic tool-call decision per turn |
| **error handling / cancel** | User can cancel; partial output is useful; you have an aggregation buffer | Step is inside a retry wrapper; partial output is garbage; idempotency matters |
| **logging / cost accounting** | You finalize on the terminal event and record `usage` from it | You log one request, one response, one usage object — simplest accounting |

### 2.1 How to score

For each scenario, fill in S or R per axis. Count. If 4+ axes agree, that is the choice. If
split, apply the default rule.

---

## 3. The default rule

Two sentences you can tattoo on a runbook:

1. **If the step's output feeds another workflow step, use request/response.**
2. **If the step's output is user-visible text in an interactive UI, use streaming.**

Everything else: justify on the axes above. If you cannot name the human who benefits from
streaming, you do not need streaming.

---

## 4. Worked scenarios

| # | Scenario | User-visible? | Downstream dep? | Tool-call pattern | Choice | Justification (axes) |
|---|----------|---------------|-----------------|-------------------|--------|----------------------|
| a | Chat widget in a support app | Yes, live | No (text goes to user) | Occasional retrieval tool | **Streaming** | user-visibility=S, latency-perception=S (TTFT matters), downstream=S (user is the sink) |
| b | Extract invoice fields into a DB row | No | Yes (DB insert, next step validates) | None, structured output | **Request/response** | user-visibility=R, downstream=R, error-handling=R (partial JSON is unparseable) |
| c | Overnight queue -> email digest at 7am | No, batch | Yes (goes into email template) | None | **Request/response** | user-visibility=R, latency-perception=R (no human waiting), accounting=R |
| d | Live voice assistant | Yes, realtime | Partial (TTS speaks chunks) | Streaming tool calls common | **Streaming** (realtime API) | user-visibility=S, latency-perception=S (TTFT critical), downstream=S (TTS consumes partials) |
| e | Generate a 12-step plan an agent will execute | Maybe shown | Yes (executor needs full plan) | None in this step | **Request/response** | downstream=R (executor needs whole plan), error-handling=R, tool-interleaving=R |
| f | Draft a long document the user edits inline | Yes, live | No (user edits) | None | **Streaming** | user-visibility=S, latency-perception=S (long output), downstream=S |
| g | Retry wrapper around a sub-step | No | Yes (caller of wrapper) | N/A | **Request/response** | error-handling=R (retries need atomic responses), accounting=R, downstream=R |
| h | Developer notebook / REPL | Yes, interactive | No | Possibly tools | **Streaming** | user-visibility=S, latency-perception=S, downstream=S |

### 4.1 Edge cases worth calling out

- **Scenario b** could be tempted toward streaming "so we can show a progress indicator".
  Resist. A spinner is cheaper than a streaming aggregator plus partial-JSON parser.
- **Scenario e**: if you want to show the plan to a human reviewer, run the step
  request/response, then stream a *second* "explain this plan" step for the UI.
- **Scenario d**: voice is the main case where downstream (TTS) legitimately consumes partial
  output. Use the vendor's realtime API, not raw Responses/Messages streaming.

---

## 5. Streaming implementation on both providers

Both snippets assume the current SDKs: `openai>=1.x` and `anthropic>=0.40`. Both finalize on
the terminal event and record usage.

### 5.1 OpenAI Responses — streaming aggregation

```python
from openai import OpenAI

client = OpenAI()

def stream_openai(prompt: str) -> dict:
    buffer = []
    usage = None
    response_id = None

    with client.responses.stream(
        model="gpt-4o-mini",
        input=prompt,
    ) as stream:
        for event in stream:
            # event.type examples:
            #   response.created
            #   response.output_text.delta
            #   response.output_text.done
            #   response.completed
            if event.type == "response.created":
                response_id = event.response.id
            elif event.type == "response.output_text.delta":
                buffer.append(event.delta)
                # optionally flush to UI here
            elif event.type == "response.completed":
                usage = event.response.usage  # finalize on terminal event
        # get_final_response() also works for the completed object
        final = stream.get_final_response()

    return {
        "id": response_id or final.id,
        "text": "".join(buffer),
        "usage": {
            "input_tokens": usage.input_tokens if usage else final.usage.input_tokens,
            "output_tokens": usage.output_tokens if usage else final.usage.output_tokens,
        },
    }
```

Notes:
- The context manager (`with ... as stream`) guarantees the socket closes even on exception.
- Always read `usage` from `response.completed` (or `get_final_response()`), never estimate
  from token counting the buffer.
- For tool calls, additional event types fire (`response.output_item.added` with a
  `function_call` item, plus argument deltas). Aggregate arguments the same way, then dispatch
  after `response.completed`.

### 5.2 Anthropic Messages — streaming aggregation

```python
import anthropic

client = anthropic.Anthropic()

def stream_anthropic(prompt: str) -> dict:
    buffer = []
    input_tokens = 0
    output_tokens = 0
    message_id = None
    stop_reason = None

    with client.messages.stream(
        model="claude-haiku-4-5",
        max_tokens=1024,
        messages=[{"role": "user", "content": prompt}],
    ) as stream:
        for event in stream:
            # event.type examples:
            #   message_start
            #   content_block_start
            #   content_block_delta
            #   content_block_stop
            #   message_delta
            #   message_stop
            if event.type == "message_start":
                message_id = event.message.id
                input_tokens = event.message.usage.input_tokens
            elif event.type == "content_block_delta":
                if event.delta.type == "text_delta":
                    buffer.append(event.delta.text)
            elif event.type == "message_delta":
                # cumulative output usage arrives here
                output_tokens = event.usage.output_tokens
                stop_reason = event.delta.stop_reason
            # message_stop is the terminal event
        final = stream.get_final_message()

    return {
        "id": message_id or final.id,
        "text": "".join(buffer),
        "stop_reason": stop_reason or final.stop_reason,
        "usage": {
            "input_tokens": input_tokens or final.usage.input_tokens,
            "output_tokens": output_tokens or final.usage.output_tokens,
        },
    }
```

Notes:
- `input_tokens` is finalized at `message_start`. `output_tokens` is finalized at
  `message_delta` (just before `message_stop`).
- `stream.text_stream` is a convenience iterator over text deltas only; the raw event stream
  is required if you need tool-call deltas or usage.
- For tool use, `content_block_start` with `type=tool_use` begins a block, and
  `input_json_delta` events stream the JSON arguments. Assemble the arguments string, parse
  once at `content_block_stop`.

### 5.3 Request/response equivalents (for comparison)

```python
# OpenAI Responses — non-streaming
resp = client.responses.create(model="gpt-4o-mini", input=prompt)
text = resp.output_text
usage = resp.usage

# Anthropic Messages — non-streaming
msg = client.messages.create(
    model="claude-haiku-4-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": prompt}],
)
text = "".join(b.text for b in msg.content if b.type == "text")
usage = msg.usage
```

Four lines each. This is the baseline streaming has to earn a reason to deviate from.

---

## 6. Operational pitfalls

### 6.1 Dropped connections mid-stream

Streaming connections drop. Proxies, load balancers, and client WiFi all contribute. Your
aggregator must:

1. Keep a buffer that is safe to abandon (no side effects until terminal event).
2. On disconnect before the terminal event, treat the request as failed. Do not persist the
   partial text as if it were a completion.
3. Retry at the request level with a fresh call. Do not attempt to "resume" a stream — neither
   provider supports stream resumption.
4. If the step is user-facing, surface "connection lost, retrying" rather than freezing the
   typewriter effect.

Request/response retries are simpler: send the same payload with the same idempotency key and
exponential backoff. No partial state to clean up.

### 6.2 Cost accounting footguns

- **Always** record `usage` from the terminal event (`response.completed` for OpenAI,
  `message_delta` / `message_stop` for Anthropic). Never estimate from `len(buffer)` or
  client-side tokenization — they drift from the server's billed count.
- Client-side or proxy buffering can swallow the final event if the client closes the socket
  early. Use the SDK's context manager and `get_final_response()` / `get_final_message()`.
- If you aggregate at a proxy (e.g., a gateway that re-emits SSE), log `usage` at the proxy
  from the terminal event, not from your own token counter.

### 6.3 Tool calls under streaming

Streaming tool-call arguments arrive as JSON fragments. Parse once, at the block's terminal
event (`response.output_item.done` on OpenAI, `content_block_stop` on Anthropic). Parsing
partial JSON mid-stream is a well-known bug source. If the team wants mid-stream rendering
of tool arguments, pick a partial-JSON parser as a separate design exercise and pin the
choice in the step's design doc — it is out of scope for this selection drill.

### 6.4 Backpressure and slow consumers

If the UI consumer is slower than the token stream, you will accumulate memory in the buffer.
Bound the buffer or drop deltas to the UI while still appending to the server-side aggregate.
Never drop deltas from the aggregate used for the final text.

### 6.5 Logging

- Streaming: log one event with the full aggregated text and usage, at the terminal event.
  Do not log every delta — your log bill will exceed your LLM bill.
- Request/response: log one request, one response, one usage. Simplest observability path.

### 6.6 Timeouts

- Request/response: a single overall timeout (e.g., 60s) is sufficient.
- Streaming: use an **idle** timeout between events (e.g., 20s of no new event) plus an
  overall ceiling. A long stream that is making progress should not be killed.

---

## Validation

Run through this checklist on your submission:

- [ ] Each of the 6-8 scenarios has a choice (streaming or request/response) and cites at
      least one axis from Section 2.
- [ ] The default rule (Section 3) is quoted verbatim or paraphrased in the rubric.
- [ ] Scenarios (b), (c), (e), (g) are all request/response.
- [ ] Scenarios (a), (d), (f), (h) are all streaming.
- [ ] Both provider snippets finalize on the terminal event and read `usage` from the final
      object, not from a client-side token count.
- [ ] Both snippets use the SDK context manager (`with client.*.stream(...) as stream:`).
- [ ] Dropped-connection handling is described: no partial-persistence, retry at request
      level, no stream-resume.
- [ ] Logging section states one aggregated log line per stream, not one per delta.

---

## Rubric

| Criterion | Weight | Full credit |
|-----------|--------|-------------|
| Correct streaming vs API-level definition | 10% | Mentions SSE/chunked, event types, terminal event |
| Decision rubric covers all 6 axes | 20% | Each axis has a clear S-vs-R trigger |
| Default rule stated explicitly | 10% | Both halves (feeds-step -> R, user-visible-UI -> S) |
| Scenario table complete and correct | 25% | All 6-8 scenarios, columns filled, correct choices |
| OpenAI streaming snippet | 10% | Uses Responses streaming, finalizes usage on completion |
| Anthropic streaming snippet | 10% | Uses Messages streaming, reads usage from message_delta |
| Operational pitfalls | 10% | Covers drops, cost accounting, tool-call parsing, logging |
| References cite official docs | 5% | OpenAI + Anthropic streaming docs linked |

Pass: >= 70%. The scenario table and operational pitfalls carry the most weight because they
are what a workflow specialist is actually paid to get right.

---

## Common mistakes

1. **Streaming for machine consumers.** Streaming a step whose output is parsed as JSON by the
   next step. The downstream has to wait for the terminal event anyway; you added complexity
   for zero latency benefit.
2. **Persisting partial output on disconnect.** Writing the aggregated buffer to the DB when
   the stream died before `response.completed` / `message_stop`. You just stored a truncated
   completion as if it were final.
3. **Client-side token counting.** Logging `len(tokenizer.encode(buffer))` as the billed
   usage. It drifts from the provider's count. Read `usage` from the terminal event.
4. **Mid-stream JSON parsing.** Trying to `json.loads` a tool-call argument buffer before the
   block's terminal event. Parse once, at the block boundary.
5. **No idle timeout.** Using only an overall timeout on a streaming call. A stuck connection
   with no deltas will hold the request open until the overall limit.
6. **Logging every delta.** One log line per token. Observability cost balloons, and the logs
   become unreadable. Log once at the terminal event with aggregated text.
7. **Streaming inside a retry wrapper.** The retry has to decide "was this a real failure or a
   partial success?" for every attempt. Make the inner step request/response; stream only at
   the outermost UI layer if needed.
8. **Assuming streaming is cheaper.** It is not. Same model, same tokens, same price. The only
   thing streaming buys you is perceived latency for a human watcher.

---

## References

- OpenAI, "Streaming responses" guide, https://platform.openai.com/docs/guides/streaming-responses
- OpenAI, Responses API streaming reference, https://platform.openai.com/docs/api-reference/responses-streaming
- Anthropic, "Streaming Messages", https://docs.anthropic.com/en/docs/build-with-claude/streaming
- Anthropic, Messages API reference (streaming events section),
  https://docs.anthropic.com/en/api/messages-streaming
- OWASP Top 10 for LLM Applications (for the error-handling and output-handling angle),
  https://genai.owasp.org/llm-top-10/
