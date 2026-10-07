# `fm serve` — the OpenAI-compatible API, in full

`fm serve` turns the on-device Apple Foundation Model into a local OpenAI Chat
Completions endpoint. It is the most immediately useful thing in the whole CLI:
any OpenAI-compatible client works against it, offline, with no API key and no
per-token cost.

Observed on macOS 27.0 (`26A5425a`), `FoundationModels` 2.0.68,
verified 2026-09-06.

> **Read §5 before wiring up an agent.** Tool calling regressed on this build: the
> server no longer emits `tool_calls`. Everything else got better.

---

## 1. Starting it

```bash
fm serve                              # TCP, 127.0.0.1:1976
fm serve --host 0.0.0.0 --port 1976   # TCP, custom bind
fm serve --socket /tmp/fm.sock        # Unix-domain socket
```

`--socket` is mutually exclusive with `--host`/`--port`. Apple's own help
recommends the socket for local Python bindings.

The banner reports `access loopback-only` when bound to `127.0.0.1`. **No
authentication is performed at all** — the `Authorization` header is neither
required nor checked. Binding to `0.0.0.0` exposes an unauthenticated inference
endpoint to your whole network; do it deliberately or not at all.

**The banner and access log are TTY-gated.** Redirect stdout and the log file is
empty — `fm serve > serve.log 2>&1` captures nothing. Use a pty:

```bash
tmux new-session -d -s fmserve 'fm serve --port 1976'
tmux capture-pane -t fmserve -p -S -200
```

---

## 2. Endpoints

| Method | Path | Behavior |
|--------|------|----------|
| `GET`  | `/health` | `{"status":"fm serve is running","models":[{name,available,reason?}]}` |
| `GET`  | `/v1/models` | OpenAI model list; `id` is `system`, `owned_by:"Apple"` |
| `POST` | `/v1/chat/completions` | Chat completions, streaming and non-streaming |

There is **no** `/v1/embeddings`, `/v1/completions`, or `/v1/responses`; those
paths return 404.

Both discovery endpoints now list a single model. The `pcc` entry is gone as of 2.0.68:

```json
{"status":"fm serve is running","models":[{"name":"system","available":true}]}
```

---

## 3. Which request parameters actually do something

| Parameter | Accepted | Honored | Evidence |
|---|---|---|---|
| `model` | ✅ | ✅ | only `system`; anything else → 400 `Unknown model` |
| `messages` | ✅ | ✅ | `system` / `user` / `assistant` / `tool` roles parse; `function` → 400 |
| `stream` | ✅ | ✅ | SSE frames + `[DONE]` |
| `temperature` | ✅ | ✅ | `0.0` deterministic across repeated samples |
| `response_format` | ✅ | ✅ | `json_schema` constrains output — §4 |
| `tools` | ✅ | ⚠️ **partly** | shapes the output but returns no `tool_calls` — §5 |
| `tool_choice` | ✅ | ⚠️ partly | `"auto"`/`"none"` parse; `"required"`/named → **HTTP 500** |
| `max_tokens` | ✅ | ❌ **ignored** | see below |
| `stop` | ❌ | — | 400 `stop sequences are not supported.` |
| `n` > 1 | ❌ | — | 400 `Only a single completion per request is implemented.` |
| `reasoning_effort` | ❌ | — | 400 `not supported by the 'system' model.` |

**`max_tokens` still does nothing.** Asking for a bounded answer overshoots freely,
and `finish_reason` is never `"length"`:

| `max_tokens` | `completion_tokens` returned | `finish_reason` |
|---:|---:|---|
| 1 | 75 | `stop` |
| 5 | 75 | `stop` |
| 20 | 85 | `stop` |

If you need bounded output, constrain it in the prompt or with a schema — the
server offers no way to cap generation.

New on 2.0.68, three parameters that used to be accepted-and-ignored now **fail
loudly** instead. That is an improvement: a client asking for `stop` sequences
previously got silently wrong behaviour.

---

## 4. Structured output — new, and undocumented

`response_format: {"type":"json_schema"}` is supported and appears nowhere in
`fm serve --help`.

```bash
curl -s localhost:1976/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model":"system","stream":false,
  "messages":[{"role":"user","content":"A classic sci-fi film."}],
  "response_format":{"type":"json_schema","json_schema":{"name":"Movie","schema":{
    "type":"object","additionalProperties":false,"required":["title","year"],
    "properties":{"title":{"type":"string"},"year":{"type":"integer"}}}}}}'
```
```json
{"title": "2001: A Space Odyssey", "year": 1968}
```

Two things worth noting:

- **`json_object` is refused**: *"response_format type 'json_object' is not
  supported. Use 'json_schema' instead."* There is no free-form JSON mode.
- **`x-order` is not required here.** The CLI's `--schema` path rejects any schema
  lacking Apple's `x-order` extension; the HTTP path accepts plain JSON Schema.
  That makes `fm serve` the friendlier way to do constrained decoding from a
  standard client. See [`guided-generation.md`](guided-generation.md).

Given §5, this is now **the** way to get structured data out of `fm serve`.

### Vision over HTTP

`image_url` content parts work, but only as inlined data URLs:

```jsonc
{"role":"user","content":[
  {"type":"text","text":"What text is in this image?"},
  {"type":"image_url","image_url":{"url":"data:image/png;base64,iVBORw0…"}}]}
```

Remote URLs are refused with an explicit note:

```
image_url must be inlined as 'data:image/<type>;base64,<bytes>'; got 'https'.
Note: fm serve does not fetch remote URLs.
```

---

## 5. Tool calling is broken on this build

On 2.0.62 this section documented working tool calls. On 2.0.68 the same request
produces a normal assistant message.

```bash
curl -s localhost:1976/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model":"system","stream":false,
  "messages":[{"role":"user","content":"Weather in Paris? Use the tool."}],
  "tools":[{"type":"function","function":{
     "name":"get_weather",
     "description":"Get the current weather for a city",
     "parameters":{"type":"object",
       "properties":{"city":{"type":"string","description":"City name"}},
       "required":["city"]}}}]}'
```
```json
{"choices":[{"index":0,"finish_reason":"stop",
  "message":{"role":"assistant","refusal":null,
             "content":"{\"city\": \"Paris\"}",
             "tool_calls":null}}]}
```

The tool's `parameters` schema is still applied as a generation guide — the model
emits exactly the argument object — but it is delivered as **prose content**, with
`finish_reason:"stop"` and `tool_calls: null`. Streaming behaves the same way: the
JSON arrives as ordinary `content` deltas, character by character.

### What still works, and what doesn't

| Direction | Status |
|---|---|
| **Model → client** (emitting a tool call) | ❌ **broken** — no `tool_calls`, ever |
| **Client → model** (feeding a tool result back) | ✅ works — `assistant.tool_calls` + `role:"tool"` is accepted and the model uses the result |
| `tool_call_id` validation | ✅ works — unmatched id → 400 `tool message references unknown tool_call_id: 'nope'` |
| Multi-tool selection | ❌ broken — with `add` and `get_weather` defined, *"Add 2 and 3"* returns `The result of adding 2 and 3 is 5.` |
| `tools` without `function.description` | ❌ 400 (unchanged) |
| `tool_choice:"required"` / named | ❌ 500 `An unsupported generation guide was used.` |

The asymmetry is the whole problem: the inbound half of the protocol is intact,
but the model never *asks* for a tool, so an agent loop can never start.

### `function.description` is still mandatory

Omit it and the entire request is rejected before the model runs:

```json
{"error":{"type":"invalid_request_error","code":"400",
          "message":"Invalid JSON: The data couldn’t be read because it is missing."}}
```

It is the same Swift `Codable` `keyNotFound` message that a schema missing
`x-order` produces — it always means a **required key is absent**.

### What to do instead

1. **Turn tool calling off** in your client. If you enabled it after the 2.0.62
   finding, turn it back off — leaving it on yields silent wrong behaviour, not an
   error.
2. **Use `response_format: json_schema`** (§4) for structured extraction. That is
   the supported path and it actually returns what you asked for.
3. **Do tool dispatch yourself.** Ask for a schema-constrained decision object, and
   route on it in your own code.

---

## 6. Response shapes

### Non-streaming

```json
{
  "id":"chatcmpl-…","object":"chat.completion","model":"system","created":1788673043,
  "choices":[{"index":0,"finish_reason":"stop",
              "message":{"role":"assistant","content":"Red and blue.","refusal":null}}],
  "usage":{"prompt_tokens":59,"completion_tokens":9,"total_tokens":68,
           "prompt_tokens_details":{"cached_tokens":0},
           "completion_tokens_details":{"reasoning_tokens":0}}
}
```

`message.refusal`, `prompt_tokens_details.cached_tokens` and
`completion_tokens_details.reasoning_tokens` were `null` or `0` in every response
observed — shape compatibility, not live signals.

Token accounting is real, and it exposes the fixed system-prompt overhead on every
request. **That overhead dropped sharply on 2.0.68:** a one-word prompt reported
`prompt_tokens: 204` on 2.0.62 and reports **56** now — roughly 202 tokens of
hidden framing down to **~54**. See
[`limits-and-performance.md`](limits-and-performance.md).

### Streaming

Standard SSE, terminated by `[DONE]`:

```
data: {"id":"chatcmpl-…","choices":[{"delta":{"role":"assistant"}}],"model":"system"}
data: {"id":"chatcmpl-…","choices":[{"delta":{"content":"1,"}}],"model":"system"}
data: {"id":"chatcmpl-…","choices":[{"delta":{},"finish_reason":"stop"}],…}
data: [DONE]
```

No `usage` block is emitted on the streaming path.

---

## 7. CORS, and why a browser cannot call this

New on 2.0.68. Preflight is permissive; the actual cross-origin request is blocked.

```console
$ curl -i -X OPTIONS localhost:1976/v1/chat/completions \
    -H 'Origin: https://example.test' -H 'Access-Control-Request-Method: POST'
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://example.test
Access-Control-Allow-Methods: GET, POST, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 600
Vary: Origin

$ curl -i localhost:1976/v1/chat/completions -H 'Origin: https://example.test' \
    -H 'Content-Type: application/json' -d '{"model":"system","messages":[…]}'
HTTP/1.1 403 Forbidden
{"error":{"code":"403","type":"permission_denied","message":"Cross-site requests are not allowed."}}
```

The access log labels it `403 · CSRF`. Since the server has no authentication, this
is the only thing stopping any web page you visit from driving your local model.
Requests without an `Origin` header — every CLI and SDK client — are unaffected.

---

## 8. Errors

OpenAI-style envelope throughout.

| Status | `type` | Trigger |
|---|---|---|
| 400 | `invalid_request_error` | missing required key (tool `description`), bad `tool_call_id`, unsupported `response_format` / `stop` / `n` / `reasoning_effort`, empty `messages`, `role:"function"`, unknown model |
| 403 | `permission_denied` | cross-origin request |
| 413 | — | payload too large |
| 431 | — | request headers too large |
| 500 | `server_error` | `tool_choice` forcing |

---

## 9. Wiring it into clients

Any OpenAI-compatible SDK works. Point the base URL at the server and use any
non-empty key:

```bash
fm serve --port 1976 &
export OPENAI_BASE_URL="http://127.0.0.1:1976/v1"
export OPENAI_API_KEY="not-checked"
```

```python
from openai import OpenAI
client = OpenAI(base_url="http://127.0.0.1:1976/v1", api_key="not-checked")
print(client.chat.completions.create(
    model="system",
    messages=[{"role": "user", "content": "Name two colors."}],
    temperature=0.0,
).choices[0].message.content)
```

For an agent framework using an OpenAI-compatible provider (the example below is
[opencode](https://github.com/sst/opencode); the shape is the same elsewhere):

```jsonc
"fm": {
  "npm": "@ai-sdk/openai-compatible",
  "options": { "baseURL": "http://127.0.0.1:1976/v1", "apiKey": "not-checked" },
  "models": { "system": { "tool_call": false } }
}
```

Note `"tool_call": false` and the absence of a `pcc` entry — both changed on 2.0.68.

### Checklist when a client fails on every call

1. **Accept the licence first.** `sudo fm license` — `fm serve` will not start
   otherwise, and the failure is a legal notice on stderr, not an HTTP error.
2. **Disable tool calling.** §5. This is the most likely cause of an agent that
   loops or does nothing.
3. **Every tool definition still needs a `description`** if you send `tools` at all.
4. **Don't force `tool_choice`.** Unset or `"auto"` only.
5. **Don't rely on `max_tokens`.** It is ignored.
6. **Budget ~54 tokens** of hidden system prompt against the ~8K context.
7. **Drop `stop` and `n`** — they now 400 rather than being ignored.
