# fm-guide

A practical guide to `fm`, the Foundation Models command-line tool that ships with macOS 27. `fm` runs Apple's on-device language model from the terminal, and with `fm serve` it becomes a local OpenAI-compatible endpoint: offline, no API key, no per-token cost.

Apple's built-in help covers the flags. This guide covers what you only find out by using the tool: the limits, the gotchas, and the parts that don't do what they say.

**Tested on:** macOS 27.3.1 (`26C91`), `FoundationModels` 2.2.12, Apple silicon, 2026-12-22. Behavior changes between releases, so check against your build. The previous edition covered macOS 27.0 (`26A5425a`), 2.0.68.

## The guides

| Guide | What's in it |
|---|---|
| [CLI reference](docs/cli-reference.md) | Every command and flag, custom model providers, chat slash commands, exit codes, and a bug in Apple's own help text |
| [Serve API](docs/serve-api.md) | Endpoints, which parameters actually do something, structured output, vision, tool calling, cross-site rules, errors, and wiring up clients (OpenAI SDK, opencode) |
| [Guided generation](docs/guided-generation.md) | Which JSON Schema features are enforced, ignored or refused, arrays of objects, and extraction recipes |
| [Limits and performance](docs/limits-and-performance.md) | Measured context ceiling, latency and throughput, determinism, guardrail levels |

## Quick start

### 1. Accept the terms

`fm` refuses every command, `--help` included, until an admin accepts Apple's terms. An OS update can reset this:

```bash
sudo fm license
fm license --status
```

### 2. Start the server

```bash
fm serve                       # http://127.0.0.1:1976
```

### 3. Call it

With the OpenAI Python SDK:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:1976/v1", api_key="unused")
print(client.chat.completions.create(
    model="system",
    messages=[{"role": "user", "content": "Name two colors."}],
    temperature=0.0,
    stream=False,              # fm serve streams by default
).choices[0].message.content)
```

## The short version

| Topic | What to know |
|---|---|
| Context | 8,192 tokens for prompt **and** answer. About 54 go to a hidden system prompt on every call, which leaves roughly 6,000 words, minus the length of the answer. |
| Speed | 33–36 tokens/s generation, measured on a busy machine (42–46 on macOS 27.0). Prefill, the time spent reading the prompt, runs at about 1,000 tokens/s and slows down as the prompt grows. |
| Structured output | `fm respond --schema` and `fm serve`'s `response_format: json_schema` both constrain the output. Some constraints, such as `maxLength`, `exclusiveMaximum` and integer `enum`, are accepted and **silently ignored** by `--schema`. |
| `fm serve` | Chat Completions with streaming, tool calling, vision, and JSON-schema output. Streams unless told not to. `max_tokens` is accepted and **ignored**; use `max_completion_tokens`. `stop`, `n`, and `reasoning_effort` return 400. |
| Tool calling | Works on 2.2.12, including several tools and forced choice. Every tool needs a `description` and `parameters`. |
| `pcc` | Apple's larger cloud model. Terminal app only, no piped input, and a quota that can run out fast. Everything else in this table is about the on-device model. |
| Security | `fm serve` has no authentication. Keep it on `127.0.0.1` or a Unix socket. |

## What's new in this edition

Changed since macOS 27.0:

- Tool calling in `fm serve` works again. If you turned it off because of this guide, turn it back on.
- `--schema` takes ordinary JSON Schema. The `x-order` key is now optional, inline arrays of objects work, and you can pass the JSON directly.
- New: `fm config`, custom model providers, `fm models` (replaces `fm available`), and a `pcc` model that runs on Apple's servers.
- `pcc` doesn't suit automation. It only runs in the Terminal app with the keyboard as input; piped input is refused. Its quota ran out after four short prompts in our test.
- You have to accept the license again. The terms went from version 1.0 to 1.1, and `fm` refuses to run until an admin accepts them.

Measured for the first time, so these may not be new:

- `fm serve` streams by default. Clients must send `"stream": false` to get a normal JSON response. The quick start in the previous edition of this guide fails without it.
- Prompt and answer share the 8,192-token window. Running over returns an error and you lose the text. The previous edition said the answer didn't count, based on a test that relied on `max_tokens`, which the server ignores.
- `max_completion_tokens`, `seed` and `top_p` work. `max_tokens` is still ignored.

## How this was made

Everything here comes from running the shipped `fm` tool and its HTTP server, reading its help and manual page, and measuring what they return. Nothing is decompiled, extracted, or redistributed from Apple software. It was all checked on one machine and one build. Read the [disclaimer](DISCLAIMER.md).

## License

The writing is [MIT licensed](LICENSE). `fm`, Foundation Models, and Apple Intelligence belong to Apple.
