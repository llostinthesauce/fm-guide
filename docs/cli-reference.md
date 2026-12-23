# `fm` CLI reference

Every command and flag, captured by running the tool. ANSI colors stripped.
The `fm serve` HTTP API has its own document: [`serve-api.md`](serve-api.md).

**Build:** macOS 27.3.1 (`26C91`) · `FoundationModels.framework` 2.2.12 · `/usr/bin/fm` dated 2026-12-18 · verified 2026-12-22.
The previous edition covered macOS 27.0 (`26A5425a`), 2.0.68. Builds in between were not
tested, so "changed" below means "changed somewhere between those two".

```
% fm <command> [options]
```

There is now a manual page too: `man fm`.

## What changed since macOS 27.0 (`26A5425a`)

| | 2.0.68 | 2.2.12 |
|---|---|---|
| Models | `system` only | `system`, `pcc`, and models from a custom provider |
| Availability check | `fm available` | **`fm models`** (`available` still works, with a deprecation warning) |
| `fm quota-usage` | removed | back |
| `fm config` | — | new: default model, default provider, named providers |
| `--model-provider` | — | new on `respond`, `chat`, `serve`, `models` |
| `--schema` | file path, `x-order` required | file path **or inline JSON**, `x-order` optional |
| `fm chat` | — | screen-reader mode, `/quit` |
| Licence | FM1 version 1.0 | FM1 version 1.1, must be accepted again |

## Before anything runs: the licence gate

`fm` refuses every command, `--help` included, until the Legal Notice & Terms
have been accepted machine-wide by a privileged user. `fm license` itself is the
exception.

```console
$ fm respond 'hi'
YOU HAVE NOT AGREED TO THE FOUNDATION MODELS CLI LEGAL NOTICE & TERMS.
Agreeing to the Foundation Models CLI Legal Notice & Terms applies to every user on
the machine, so it must be run as a privileged user (e.g. 'sudo fm license').

$ fm license --show        # read the terms without being prompted
$ sudo fm license          # prints the notice, asks whether you agree
$ fm license --status
Agreed to license FM1 version 1.1 on Dec 22, 2026 at 20:29.
```

**An OS update can lock `fm` again.** Accepting version 1.0 on macOS 27.0 did not
carry over: on 27.3.1 every command refused until version 1.1 was accepted. If a
script that uses `fm` stops working after an update, check `fm license --status`
first. According to `man fm`, declining exits with status `69`.

There is still **no `fm --version`**: `Error: Unknown option '--version'` (exit `64`).

## Commands

| Command | Purpose |
|---------|---------|
| `respond` | Generate a response to a prompt (one-shot) |
| `chat` | Interactive chat session (persisted to `~/.fm/sessions/`) |
| `count-tokens` | Count tokens with the on-device tokenizer |
| `schema` | Generate a JSON generation schema (for guided generation) |
| `serve` | Start a Chat Completions API server |
| `models` | Check model availability (was `available`) |
| `quota-usage` | Check Private Cloud Compute quota |
| `config` | View and edit `~/.fm/config.json` |
| `license` | Show and agree to the Legal Notice & Terms |

## Models

| Model | Meaning |
|-------|---------|
| `system` | On-device Apple Foundation Model (default) |
| `pcc` | Apple Foundation Model on Private Cloud Compute |
| `<model>` | Any model served by a `--model-provider` |

```console
$ fm models
  Apple Foundation Models
  ✓ system (AFM 3 Core Advanced)
  ✓ pcc (AFM 3 Cloud)
```

`fm models` now names the models. These are the names on the test machine.

### `pcc` needs the Terminal app and keyboard input

`pcc` sends your prompt to Apple's servers, so it is neither offline nor unlimited. It also
checks how `fm` was started:

| How `fm` runs | `pcc` |
|---|---|
| In the Terminal app, from the prompt or a script, with the keyboard as input | ✅ |
| Same, with the *output* piped or redirected | ✅ |
| Terminal app, with *input* piped or redirected (`echo … \| fm`, `< /dev/null`) | ❌ |
| `fm serve` in the foreground in the Terminal app | ✅ accepted (the quota had already run out) |
| `fm serve` started in the background by a script | ❌ |
| Another app's shell, including a `tmux` session started from it | ❌ |

Every ❌ gives the same message, even inside the Terminal app, where it makes no sense:

```console
$ echo 'Say hello in three words.' | fm respond --model pcc
Error: Private Cloud Compute is not available in this context. Please use the Terminal app.
```

So don't plan on `pcc` for pipelines, scheduled jobs or editor plugins. `system` has none of
these limits.

**The quota can be small.** On the test account, `fm quota-usage` said `✓ Available`, four
one-line prompts succeeded, and the fifth failed with `The session has been rate limited.`
The quota then showed as depleted until a reset about five hours later. Earlier use that day
is unknown, so read this as one data point, not as Apple's limit.

Those four replies took 0.7–1.2 s each. `--use-case content-tagging` had no visible effect:
`pcc` answered in prose instead of tags, without an error. Schemas, images, tools and context
size on `pcc` are **untested**, because the quota ran out first.

An unknown model name is refused before anything runs:

```console
$ fm respond --model nope 'Say hi.'
Error: Unknown model 'nope'. Built-in models are 'system' and 'pcc'; to use another model, pass --model-provider.
```

---

## `fm respond`

```
fm respond [options] '<prompt>'
echo '<prompt>' | fm respond            # reads stdin
```

| Option | Notes |
|--------|-------|
| `-m, --model <model>` | `system`, [`pcc`](#pcc-needs-the-terminal-app-and-keyboard-input), or a provider's model |
| `--model-provider <p>` | Chat Completions provider: a configured name or a base URL |
| `--model-provider-header <h>` | Extra provider header, `'Name: Value'` (repeatable) |
| `-i, --instructions <text>` | System instructions |
| `--schema <file\|json>` | JSON schema file or inline JSON → **constrained/guided generation** |
| `--text <text>` | Add a text segment to the prompt (repeatable) |
| `--image <path>` | Add an image (multimodal / vision, repeatable) |
| `--label <name>` | Label for the corresponding `--image`, paired by order. **Requires `--tool`.** |
| `--tool <name>` | Enable a built-in tool: `barcode` or `ocr` (repeatable) |
| `--resume <file>` | Continue a saved conversation from its transcript |
| `--save-transcript <file>` | Save the transcript after responding |
| `--[no-]stream` | Stream tokens (default **on**) |
| `-g, --greedy` | Greedy (deterministic) sampling. Fails with a provider: `Greedy sampling is not supported` |
| `-v, --verbose` | Verbose — prints "Creating session with …" |
| `--show-assets` | Not listed in `--help`. Prints the model assets used for the request |
| **System-model only:** | |
| `--use-case <general\|content-tagging>` | `content-tagging` returns comma-separated tags. Accepted and ignored with `pcc` |
| `--guardrails <level>` | `default` or `permissive-content-transformations` |

### Piped text plus a prompt: the piped text is dropped

If you pass a prompt argument, standard input is ignored without a warning, and the
exit status is `0`:

```console
$ echo 'The secret word is PINEAPPLE.' | fm respond --no-stream --greedy 'What is the secret word in the text I gave you?'
I cannot provide the secret word.
```

Put the question in `-i` and pipe the text:

```console
$ echo 'The secret word is PINEAPPLE.' | fm respond --no-stream --greedy -i 'Reply with only the secret word.'
PINEAPPLE
```

### `--show-assets`

Not listed in `--help`. It prints which model assets served the request:

```console
$ fm respond --no-stream --show-assets 'Name one color.'
Assets used:
- com.apple.fm.language.instruct_3b.fm_api_generic.draft?variant=generic_sparse_16.2000.81754.13.205404,0
- com.apple.fm.language.instruct_3b.fm_api_generic_3b?variant=generic_sparse_16.2000.0.13.103497,0
- com.apple.fm.language.instruct_3b.tokenizer?variant=generic_sparse_16.2000.0.13.205399,0
Blue
```

Handy for confirming which model build you're talking to after an OS update.

### Tools and labels

An unknown tool name lists the valid ones:

```console
$ fm respond --tool bogus 'hi'
Error: Unknown tool 'bogus'. Known: barcode, ocr.

$ fm respond --image a.png --label r 'x'
Error: --label has no effect without an image-using tool. Enable --tool barcode or --tool ocr (or drop the --label flag).
```

Vision does **not** require a tool. `--image` alone works — the tools add classical
Vision OCR/barcode reading on top:

```console
$ fm respond --no-stream --image receipt.png --text 'What text is in this image?'
Receipt 2026
Coffee $12.50
TOTAL: $42.50
```

Several images in one prompt work too.

**Examples that work:**
```bash
fm respond 'What is Swift?'
fm respond --greedy --no-stream 'Say hello in three words.'
#   → Hello, friend.
fm respond --use-case content-tagging 'Apple shipped a CLI for on-device AI.'
#   → Apple, CLI, on-device AI, technology, software    (sampled — varies per run)
fm respond --schema movie.json 'Give me a classic sci-fi film.'
#   → {"title": "2001: A Space Odyssey", "year": 1966, "rewatchable": true}
fm respond --image photo.jpg --text 'What is in this image?'
fm respond --image receipt.jpg --label receipt --tool ocr 'Total on this receipt?'
fm respond --save-transcript t.json 'Remember this: the parcel code is 4471. Reply OK.'
fm respond --resume t.json 'What is the parcel code?'
#   → The parcel code is 4471.
```

---

## Custom model providers and `fm config`

New since 2.0.68. `fm` can talk to any Chat Completions server, so the same commands
work against a local model server:

```bash
fm models  --model-provider http://127.0.0.1:8080/v1
fm respond --model-provider http://127.0.0.1:8080/v1 --model my-model 'Hi'
```

`--model` is required with a provider unless you set a default. To store both:

```console
$ fm config add model-provider local http://127.0.0.1:8080/v1
Added model provider 'local'.
$ fm config set default-model-provider local
$ fm config set default-model my-model
$ fm config list
default-model-provider  local
default-model           my-model
model-providers         local  http://127.0.0.1:8080/v1
```

| Subcommand | Does |
|---|---|
| `fm config list` / `path` | Show the configuration / its file path |
| `fm config get <key>` | Print `default-model` or `default-model-provider` |
| `fm config set <key> <value>` | Set either key |
| `fm config add model-provider <name> <url>` | Add or replace a named provider |
| `fm config remove model-provider <name>` | Remove one |

Tested against a small stub server:

- **A default provider redirects plain `fm respond`.** Your prompts then go to that
  server, not the on-device model. `--model system` still selects Apple's model.
- **Headers are stored in plain text** in `~/.fm/config.json` (file mode `600`), API
  keys included. `fm config list` shows the header name but not its value.
- **`remove` leaves the defaults behind.** After removing a provider,
  `default-model-provider` still names it. Set the defaults again yourself.
- `--schema` is sent on as a strict `response_format`. Whether it is enforced is up to
  the provider. If the reply isn't valid JSON you get `Failed to parse generated content.`

---

## `fm chat`

Full-screen TUI: bottom input pane, live status line, streaming Markdown rendering,
tab-completed `@path` file references (images included), and model-generated session
names. Sessions are saved to `~/.fm/sessions/` as plain text, prompts and replies
included.

```
 system (AFM 3 Core Advanced) · turn 1 · ↑ 236 · ↓ 43 · 279 / 8,192 (3% used)
```

| Option | Notes |
|--------|-------|
| `-m, --model <model>` | Model for this session |
| `--model-provider`, `--model-provider-header` | As for `respond` |
| `--set-default-model <model>` | Persist the default for future `fm chat` |
| `-r, --resume <name>` | Resume a saved session |
| `--continue` | Continue the most recent session |
| `-i, --instructions <text>` | System instructions |
| `--tool <name>` | Enable a built-in tool: `barcode` or `ocr` (repeatable) |
| `--[no-]ax-screen-reader` | Plain lines, no animation or redrawing |
| `--set-ax-screen-reader`, `--set-no-ax-screen-reader` | Persist that choice |
| `--set-ax-bell <true\|false>` | Persist the completion bell used in screen-reader mode |

**Slash commands:** `/help`, `/quit`, `/clear`, `/save [name]`, `/resume <name>`,
`/sessions`, `/model <name>`, `/instructions [text]`, `/tools [add|remove <name>]`,
`/appearance [dark|light|auto]`.

**Keys:** `Ctrl+C` exits, `↑`/`↓` browse history, `\` then `Enter` continues on the next
line, `Ctrl+W` deletes a word, `Ctrl+U`/`Ctrl+K` clear the line before/after the cursor.

The OCR tool is expensive in chat: one question about a small receipt used 1,077 input
tokens with `--tool ocr` and 236 without it. Both gave the right total.

Piping into it still falls back to a basic REPL, and saves a session:

```console
$ echo "hi" | fm chat
you> model> Hello! How can I help you today?  you>

Resume conversation with: fm chat --resume hello-start
```

---

## `fm count-tokens`

On-device tokenizer only. Output is `Token count: N` in a TTY, a bare integer when piped (`-q/--quiet` forces bare).

```bash
fm count-tokens 'What is Swift?'                      # → 5
fm count-tokens -i 'You are a helpful assistant' 'What is Swift?'   # → 65
fm count-tokens -i 'You are a helpful assistant'      # → 52
fm count-tokens --transcript session.json
fm count-tokens --image a.jpg --text 'Describe'
```

A bare prompt counts raw content only. Adding `--instructions` or `--transcript`
counts the *framed* request including chat-template turn markers — which is why
`'What is Swift?'` is 5 tokens alone and 65 with instructions attached.

Images are cheap, and their cost levels off: a 256×256 image added 67 tokens, while
640×320 and 3000×2000 images added 131 each.

`--schema` and `--verbose` are both rejected here:
`The --verbose option is not supported with the count-tokens command. Use --quiet for bare-integer output in scripts.`

---

## `fm schema object` — guided-generation schema builder

Emits a JSON Schema for use with `respond --schema`.

| Option | Notes |
|--------|-------|
| `--name <Name>` | Root object type name (required) |
| `--string/--integer/--double/--boolean <name>` | Declare a typed property |
| `--object <name> --schema <json>` | Nested object (compose with `$(fm schema object …)`); emits a `$defs` entry + `$ref` |
| `--anyOf --schema … --schema …` | Union type; choices become `$defs` + an `anyOf` array |
| `--array` / `--optional` / `--description <text>` | Modifiers on the **preceding** property |
| dot notation | `address.street` auto-creates nested objects |

`--int` works as an undocumented alias for `--integer` (Apple's own help examples use
it, but only `--integer` is listed under PROPERTY DECLARATIONS).

> **Bug in Apple's help text — still present on 2.2.12.** The USAGE block for
> `fm schema object` shows `--nested address --schema …`, but there is no such flag:
> `Error: SchemaError(… Unknown argument: --nested)`. The working flag is
> `--object`, which is what PROPERTY DECLARATIONS lists.

```bash
fm schema object --name Movie --string title --integer year --boolean rewatchable
fm schema object --name Restaurant --string title \
  --object address --schema "$(fm schema object --name Address --string zip)"
fm schema object --name SearchResult --anyOf \
  --schema "$(fm schema object --name Found --string name)" \
  --schema "$(fm schema object --name NotFound --string reason)"
```

The builder still writes an `x-order` array, but `--schema` no longer needs it, so
hand-written JSON Schema works. What is enforced, what is silently ignored, and
recipes: [`guided-generation.md`](guided-generation.md).

---

## `fm models` and `fm quota-usage`

```console
$ fm available --model system
warning: 'fm available' has been renamed to 'fm models'; 'available' still works but is deprecated.
  Apple Foundation Models
  ✓ system (AFM 3 Core Advanced)

$ fm quota-usage --model pcc          # in the Terminal app
PCC: ✓ Available
  Resets Dec 23, 2026 at 01:54

$ fm quota-usage --model pcc          # after four prompts
PCC: ✗ Depleted
  Resets Dec 23, 2026 at 01:54
```

`fm quota-usage` exits `0` even when the quota is depleted, so read the text, not the
status. Where `pcc` is refused, it exits `1`.

**Don't use bare `fm models` as a health check.** It exits `1` when *any* model is
unavailable, so it fails where `pcc` is refused even though `system` is fine. It also
takes no `--model` (`'fm models' checks every model and takes no '--model'`). The
deprecated `fm available --model system` still exits `0`; a tiny `fm respond` is the
safer test.

**Exit codes** across the CLI:

| Situation | Exit |
|---|---|
| Success | `0` |
| Runtime / validation error (`--tool bogus`, unknown command, unknown model, context overflow, `pcc` refused or over quota, any model unavailable in `fm models`) | `1` |
| Usage error (`--version`, `fm models --model pcc`, `--socket` with `--port`) | `64` |
| Terms declined, per `man fm` (not tested) | `69` |

---

## `fm serve` — Chat Completions API server

```
fm serve                              # default TCP, 127.0.0.1:1976
fm serve --host 0.0.0.0 --port 1976   # TCP, custom bind
fm serve --socket /tmp/fm.sock        # Unix-domain socket (recommended for local bindings)
fm serve --model-provider <p>         # also route other model names to a provider
```
`--socket` is mutually exclusive with `--host`/`--port`.

| Method | Path | Behavior |
|--------|------|----------|
| `GET`  | `/health` | model availability + reasons |
| `GET`  | `/v1/models` | model list |
| `POST` | `/v1/chat/completions` | streaming and non-streaming |

**The full API — request/response shapes, which parameters are actually honored,
structured output, tool calling, vision, CORS, error codes, and client wiring — is
documented separately in [`serve-api.md`](serve-api.md).**

Four things to know before you point a client at it:

- **No authentication of any kind.** Bind to `127.0.0.1` unless you mean to expose it.
- **It streams unless you say `"stream": false`.** OpenAI's API does the opposite, and
  this breaks the OpenAI Python SDK's default call.
- **Tool calling works again.** It was broken on 2.0.68.
- **`max_tokens` is ignored; `max_completion_tokens` works.**
