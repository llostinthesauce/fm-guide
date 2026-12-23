# `fm serve` — the OpenAI-compatible API, in full

`fm serve` turns the on-device Apple Foundation Model into a local OpenAI Chat
Completions endpoint. It is the most immediately useful thing in the whole CLI:
OpenAI-compatible clients work against it, offline, with no API key and no
per-token cost.

Observed on macOS 27.3.1 (`26C91`), `FoundationModels` 2.2.12,
verified 2026-12-22 with `curl` and the OpenAI Python SDK 3.76.0.

> **Changed since macOS 27.0 (`26A5425a`, 2.0.68).** Tool calling works again (§5).
> The model list has a `pcc` entry, and requests can be routed to another model server (§8).
> Tested for the first time, so not necessarily new: the `stream` default (§1), and
> `max_completion_tokens`, `seed` and `top_p` (§3).
>
> **Read §1 before anything else:** responses stream unless you turn it off.

---

## 1. Send `"stream": false` explicitly

If a request leaves `stream` out, the server answers with an SSE stream. OpenAI's API
does the opposite, so clients that rely on the default break. The OpenAI Python SDK
gets a plain string instead of a response object:

```python
client.chat.completions.create(model="system", messages=m).choices[0]
# AttributeError: 'str' object has no attribute 'choices'

client.chat.completions.create(model="system", messages=m, stream=False).choices[0]
# works
```

---

## 2. Starting it, and its endpoints

```bash
fm serve                              # TCP, 127.0.0.1:1976
fm serve --host 0.0.0.0 --port 1976   # TCP, custom bind
fm serve --socket /tmp/fm.sock        # Unix-domain socket
```

`--socket` is mutually exclusive with `--host`/`--port`. Apple's own help
recommends the socket for local Python bindings.

The banner reports `access loopback-only` on `127.0.0.1` and `access LAN-exposed` on
`0.0.0.0`. **No authentication is performed at all** — a wrong `Authorization` header is
accepted like any other. Binding to `0.0.0.0` exposes an unauthenticated inference
endpoint to your whole network; do it deliberately or not at all.

The banner and access log now reach a redirected file, which they didn't on 2.0.68. Color
codes come along:

```
20:43:46 · [POST] · /v1/chat/completions · 200 · system · 6469→3 tokens · 9.2s
```

| Method | Path | Behavior |
|--------|------|----------|
| `GET`  | `/health` | `{"status":"fm serve is running","models":[{name,available,reason?}]}` |
| `GET`  | `/v1/models` | Model list: `system`, `pcc`, plus a provider's models |
| `POST` | `/v1/chat/completions` | Chat completions, streaming and non-streaming |

There is **no** `/v1/embeddings`, `/v1/completions`, or `/v1/responses`; those
paths return 404. So does the `/api/v1` prefix that appears in Apple's help examples.

`/v1/models` lists `pcc` even when it can't be used. `/health` tells you:

```json
{"status":"fm serve is running","models":[
  {"name":"system","available":true},
  {"name":"pcc","available":false,
   "reason":"Private Cloud Compute is not available in this context. Please use the Terminal app."}]}
```

A request for `pcc` in that state returns 503. To offer `pcc`, run `fm serve` in the
foreground in the Terminal app; see the
[CLI reference](cli-reference.md#pcc-needs-the-terminal-app-and-keyboard-input). When the
quota runs out, `/health` adds the reset time and requests return 429:

```json
{"name":"pcc","available":false,
 "reason":"The Private Cloud Compute usage quota has been reached.",
 "quota":{"limit_reached":true,"approaching_limit":false,"resets_at":"2026-12-23T07:54:35Z"}}
```

The quota ran out before any `pcc` request over HTTP succeeded, so everything below is about
`system`.

---

## 3. Which request parameters actually do something

Tested against the `system` model.

| Parameter | Accepted | Honored | Evidence |
|---|---|---|---|
| `model` | ✅ | ✅ | `system` if omitted; an unknown name → 400 `Unknown model` |
| `messages` | ✅ | ✅ | `system` / `user` / `assistant` / `tool`. `developer` and `function` → 400 |
| `stream` | ✅ | ✅ | **defaults to `true`** — §1 |
| `stream_options.include_usage` | ✅ | ✅ | adds a final `usage` chunk |
| `temperature` | ✅ | ✅ | `0` was identical in 3/3 runs; `1` varied |
| `top_p` | ✅ | ✅ | `0.01` made `temperature: 2` identical in 3/3 runs |
| `seed` | ✅ | ✅ | same seed at `temperature: 1`: identical in 3/3 runs |
| `response_format` | ✅ | ✅ | `json_schema` constrains output — §4 |
| `tools`, `tool_choice` | ✅ | ✅ | §5 |
| `max_completion_tokens` | ✅ | ✅ | caps the output, but `finish_reason` doesn't say so |
| `max_tokens` | ✅ | ❌ **ignored** | see below |
| `parallel_tool_calls: false` | ✅ | ❌ ignored | still returned two calls |
| `frequency_penalty`, `logprobs`, unknown keys | ✅ | ❌ no visible effect | no error either |
| `stop` | ❌ | — | 400 `stop sequences are not supported.` |
| `n` > 1 | ❌ | — | 400 `Only a single completion per request is implemented.` |
| `reasoning_effort` | ❌ | — | 400 `only supported by the 'pcc' model or a --model-provider model.` `pcc` takes `low`, `medium` or `high`; the effect is untested |

The `developer` error is misleading: it says `Invalid JSON: The data couldn’t be read
because it isn’t in the correct format.` Send instructions as `system`.

### Capping output: `max_completion_tokens`, not `max_tokens`

| Request | `completion_tokens` | `finish_reason` |
|---|---:|---|
| `max_tokens: 1` | 105 | `stop` |
| `max_tokens: 5` | 83 | `stop` |
| `max_tokens: 20` | 97 | `stop` |
| `max_completion_tokens: 1` | 2 | `stop` |
| `max_completion_tokens: 20` | 20 | `stop` |
| `max_completion_tokens: 60` | 60 | `stop` |

**A cut-off reply looks finished.** `finish_reason` is `stop`, never `length`. Compare
`completion_tokens` with your cap to tell.

**A cut-off structured reply is worse:** the server closes the JSON, so it parses, but
required keys can be missing. This schema required both `title` and `plot`:

```console
max_completion_tokens: 5  →  {"plot": "A"}
```

---

## 4. Structured output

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

- **`json_object` is refused**: *"response_format type 'json_object' is not
  supported. Use 'json_schema' instead."* There is no free-form JSON mode.
- Plain JSON Schema is fine, and the CLI's `--schema` accepts it too now. Without Apple's
  `x-order` key the server logs a warning that properties are generated in alphabetical
  order. For when that matters, and which constraints are enforced, see
  [`guided-generation.md`](guided-generation.md).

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

## 5. Tool calling works again

It was broken on 2.0.68, where arguments came back as plain text. If you turned tool
calling off because of that, you can turn it back on for this build.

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
{"choices":[{"index":0,"finish_reason":"tool_calls",
  "message":{"role":"assistant","tool_calls":[
    {"id":"B1217C0D-…","type":"function",
     "function":{"name":"get_weather","arguments":"{\"city\": \"Paris\"}"}}]}}]}
```

A full loop through the OpenAI SDK worked: the model asked for the tool, got the result
back, and answered `The weather in Paris is rainy with a temperature of 11°C.`

| Case | Result |
|---|---|
| One tool, with or without "use the tool" in the prompt | ✅ `tool_calls` |
| Two tools defined | ✅ picks the right one |
| Prompt that needs two calls | ✅ returns both at once |
| Prompt that needs no tool | ✅ answers normally |
| `tool_choice: "auto"` | ✅ |
| `tool_choice: "required"` or a named function | ✅ (500 on 2.0.68). `required` calls a tool even for "Say hello." |
| `tool_choice: "none"` | ⚠️ no `tool_calls`, but `content` was the argument JSON, `{"city": "Paris"}` |
| Streaming | ✅ the arguments arrive in one delta, then `finish_reason: "tool_calls"` |
| Sending a tool result back | ✅ |
| Result with an unknown `tool_call_id` | ❌ 400 `tool message references unknown tool_call_id: 'nope'` |
| Tool without `description` or without `parameters` | ❌ 400 |

Each case is one or two requests with simple tools, not a reliability benchmark. This is
a small model, so test your own tools before trusting it with a long agent loop.

To forbid tools for one turn, leave `tools` out rather than sending
`tool_choice: "none"`.

### `description` and `parameters` are mandatory

OpenAI treats both as optional. Here, leaving out either one rejects the whole request:

```json
{"error":{"type":"invalid_request_error","code":"400",
          "message":"Invalid JSON: The data couldn’t be read because it is missing."}}
```

"Because it is missing" means a **required key is absent**; "isn’t in the correct
format" means a value has the wrong type or shape. For a tool with no arguments, send
`"parameters": {"type":"object","properties":{}}`.

---

## 6. Response shapes

### Non-streaming

```json
{
  "id":"chatcmpl-…","object":"chat.completion","model":"system","created":1797993298,
  "choices":[{"index":0,"finish_reason":"stop",
              "message":{"role":"assistant","content":"Blue and green.","refusal":null}}],
  "usage":{"prompt_tokens":59,"completion_tokens":9,"total_tokens":68,
           "prompt_tokens_details":{"cached_tokens":0},
           "completion_tokens_details":{"reasoning_tokens":0}}
}
```

`cached_tokens` and `reasoning_tokens` were `0` in every `system` response observed.

Token accounting exposes the fixed system-prompt overhead: a one-word prompt reports
`prompt_tokens: 56` where the raw content is 2 tokens. See
[`limits-and-performance.md`](limits-and-performance.md).

### Streaming

Standard SSE, terminated by `[DONE]`. Text arrives in chunks of roughly ten tokens, not
one at a time. With `"stream_options":{"include_usage":true}` the last chunk before
`[DONE]` carries `usage`; without it there is no usage block.

```
data: {"id":"chatcmpl-…","choices":[{"index":0,"delta":{"role":"assistant"}}],"model":"system"}
data: {"id":"chatcmpl-…","choices":[{"index":0,"delta":{"content":"1, 2, 3."}}],"model":"system"}
data: {"id":"chatcmpl-…","choices":[{"index":0,"delta":{},"finish_reason":"stop"}],…}
data: {"id":"chatcmpl-…","choices":[],"usage":{"prompt_tokens":59,"completion_tokens":17,…}}
data: [DONE]
```

---

## 7. Browsers and cross-site requests

Preflight is permissive; the actual cross-origin request is blocked.

```console
$ curl -i localhost:1976/v1/chat/completions -H 'Origin: https://example.test' \
    -H 'Content-Type: application/json' -d '{"model":"system","stream":false,"messages":[…]}'
HTTP/1.1 403 Forbidden
{"error":{"code":"403","type":"permission_denied","message":"Cross-site requests are not allowed."}}
```

| Request | Result |
|---|---|
| No `Origin` header (CLI tools, SDKs) | ✅ allowed |
| `Origin: http://localhost:<any port tried>` | ✅ allowed |
| `Origin` of another site | ❌ 403 |
| `Host` header of another name | ❌ 403 |
| `Content-Type: text/plain` | ❌ 403 |

So a web app you run on `localhost` can call the server, and a website you visit can't.
Since there is no authentication, that check is all that protects you: anything else
running on your Mac can use the endpoint. A client that sends the wrong content type
gets the same "Cross-site" message, which can be confusing.

---

## 8. Routing to another model server

New since 2.0.68. With `--model-provider`, `system` and `pcc` stay local names and
**every other model name is sent on** to that server:

```bash
fm serve --model-provider http://127.0.0.1:8080/v1
```

Tested against a small stub server:

- `/v1/models` lists the provider's models next to Apple's, all marked
  `owned_by: "Apple"`. `/health` doesn't mention them.
- A name the provider doesn't list is forwarded anyway, so a typo is the provider's
  problem, not a 400.
- `temperature`, `max_completion_tokens` and `tools` are passed on, and
  `reasoning_effort` goes out as `"reasoning": {"effort": …}`. **`max_tokens` is dropped
  silently**, and `stop` is still refused with a 400.
- Your client's own headers, `Authorization` included, are **not** forwarded. Set the
  provider's key with `--model-provider-header` when you start the server.

---

## 9. Errors

OpenAI-style envelope throughout. `code` is a string.

| Status | `type` | Trigger |
|---|---|---|
| 400 | `invalid_request_error` | malformed JSON, missing required key, bad `tool_call_id`, `tool_choice` naming an unknown function, unsupported `response_format` / `stop` / `n` / `reasoning_effort` / role, empty `messages`, unknown model |
| 403 | `permission_denied` | cross-site request (§7) |
| 404 | `not_found` | unknown path or method |
| 413 | `invalid_request_error` | body over 25 MB |
| 429 | `insufficient_quota` | `pcc` quota used up |
| 431 | `invalid_request_error` | headers over the limit (the message says 64 kB; 100 kB got through, 200 kB did not) |
| 500 | `server_error` | context overflow; safety guardrails triggered |
| 503 | `service_unavailable` | `pcc` when it isn't available |

**Don't retry every 500.** `The session's transcript exceeded the model's context size.`
and `The model's safety guardrails were triggered.` are both 500s, and both are about
your request. Read `message`.

---

## 10. Wiring it into clients

Point the base URL at the server, use any non-empty key, and send `stream` explicitly:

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
    stream=False,          # required: see §1
).choices[0].message.content)
```

For an agent framework using an OpenAI-compatible provider (the example below is
[opencode](https://github.com/sst/opencode); the shape is the same elsewhere). This
config was not rerun on 2.2.12; `tool_call` is `true` because the API now supports it:

```jsonc
"fm": {
  "npm": "@ai-sdk/openai-compatible",
  "options": { "baseURL": "http://127.0.0.1:1976/v1", "apiKey": "not-checked" },
  "models": { "system": { "tool_call": true } }
}
```

### Checklist when a client fails on every call

1. **Accept the licence**, again if you just updated macOS. Check with
   `fm license --status`.
2. **Send `"stream": false`** if the client expects a single JSON response.
3. **Give every tool a `description` and `parameters`.**
4. **Send `Content-Type: application/json`**, or you get a 403.
5. **Drop `stop`, `n` and `reasoning_effort`**, and send instructions as `system`, not
   `developer`.
6. **Use `max_completion_tokens`**, and leave room: prompt and answer share 8,192 tokens.
