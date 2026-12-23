# Limits & Performance — the numbers

Measured on macOS 27.3.1 (`26C91`), `FoundationModels` 2.2.12, Apple silicon
laptop, on-device `system` model, 2026-12-22. Absolute timings are hardware-specific; the
hard limits are not.

> **Correction.** The previous edition gave a limit of 8,132 prompt tokens and said the
> answer didn't count against it. That test relied on `max_tokens`, which the server
> ignores. On this build the prompt and the answer share 8,192 tokens, and an answer that
> runs over is an **error**, not a shorter answer.

---

## 1. Context window: 8,192 tokens, shared by prompt and answer

| Measurement | Value |
|---|---|
| Model context | **8,192** tokens (also shown in `fm chat`'s status line) |
| Largest accepted `prompt_tokens` | **8,191**, with `max_completion_tokens: 1` (one more word was rejected) |
| Fixed system-prompt overhead | **~54 tokens** |

Without an output cap, the room left for the answer decides whether a request succeeds:

| Prompt | Asked for | Result |
|---:|---|---|
| 8,166 | "OK" | ✅ 3 tokens |
| 8,191 | "OK" | ❌ 500 |
| 7,975 | a 600-word essay | ❌ 500 after 24 s, **no text returned** |
| 7,975 | the same essay, `max_completion_tokens: 100` | ✅ 100 tokens |

The third row is the expensive mistake: the model works for the whole time, reaches
8,192, and you lose everything it wrote. For long prompts through `fm serve`, set
`max_completion_tokens` so that prompt plus cap stays under 8,192. The CLI has no such
option, so leave room there instead.

An oversized prompt is a clean error, not a silent truncation:

```console
$ printf '%s' "$(python3 -c "print(' '.join(['word%d'%i for i in range(2000)]))")" | fm respond
Error: The session's transcript exceeded the model's context size.
```

`fm count-tokens` does **not** clamp — it reports 8,891 for that same prompt, so you can
use it to check first.

The overhead is directly visible through `fm serve`: a **one-word** prompt reports
`prompt_tokens: 56` where the raw content is 2 tokens. You pay for it on every call.

### What this means in practice

Roughly **6,000 words** of English, minus the length of the answer you want. Enough for
a long document, not enough for a codebase. For anything larger you must chunk;
1,500–3,000 tokens per chunk is a sensible range, because prefill slows down as prompts
grow.

### Images

| Image | Added tokens |
|---|---:|
| 256×256 | 67 |
| 640×320 | 131 |
| 3000×2000 | 131 |

---

## 2. Latency and throughput

> **These timings are pessimistic.** Two 3D renders were using most of the CPU during the
> run (load average about 75). The September numbers came from macOS 27.0 on
> the same laptop. The difference may be the load, the build, or both, so don't read it
> as a slowdown.

| Metric | 2.2.12, busy machine | 2.0.68, September |
|---|---|---|
| Generation rate | 33–36 tokens/s | 42–46 tokens/s |
| "Reply with only OK", warm, over HTTP | 0.29–0.31 s | — |
| Short greedy completion, warm, CLI | 0.41–0.47 s | 0.26–0.30 s |

Time to the first token as the prompt grows, two runs each:

| `prompt_tokens` | First token | Effective prefill |
|---:|---:|---:|
| 219 | 0.39 / 0.44 s | — (overhead-dominated) |
| 969 | 0.93 / 0.96 s | ~1,030 tok/s |
| 2,569 | 2.50 / 2.49 s | ~1,030 tok/s |
| 4,269 | 4.66 / 4.58 s | ~925 tok/s |
| 6,469 | 9.16 / 9.19 s | ~705 tok/s |
| 7,975 | 13.3 s (one run) | ~600 tok/s |

In September, 6,424 tokens took 6.7 s. Either way the shape is the same: prefill slows
down as the prompt grows, so prompt size dominates latency for anything but short inputs.
Trimming context buys far more than trimming output.

---

## 3. Determinism

| Setting | Behavior |
|---|---|
| `--greedy` (CLI) | deterministic |
| `temperature: 0` (serve) | identical in 3/3 runs |
| `seed` with `temperature: 1` (serve) | identical in 3/3 runs with the same seed |
| `top_p: 0.01` with `temperature: 2` (serve) | identical in 3/3 runs |
| No sampling parameters | varies |

Expect different text after an OS update: the model itself changes. For reproducible
extraction, combine a fixed setting with a schema
([`guided-generation.md`](guided-generation.md)).

---

## 4. Quotas

The on-device model has no quota and no token cost. The only budget is wall-clock.

`pcc` does have a quota. On the test account it was used up after four short prompts and
reset about five hours later. `fm quota-usage --model pcc` shows the state and the reset
time, but not how much is left. Details:
[CLI reference](cli-reference.md#pcc-needs-the-terminal-app-and-keyboard-input).

---

## 5. Guardrails

Over HTTP, a triggered guardrail is a 500 with
`The model's safety guardrails were triggered.` It can misfire: about 8,000 repetitions
of the word "cat" set it off. The CLI text recorded on 2.0.68,
`[Content blocked by safety guardrails.]`, was not seen again on this build.

Two levels are reachable from the CLI:

| Level | Status |
|---|---|
| `default` | ✅ |
| `permissive-content-transformations` | ✅ intended for rewrite/transform tasks over user-supplied text |

---

## 6. Summary card

| | |
|---|---|
| Context | 8,192 tokens, prompt and answer together; ~54 fixed overhead |
| Running over | 500 error, output lost |
| Generation | 33–36 tok/s on a busy machine (42–46 in September) |
| Near-full prompt | 9–13 s to the first token on a busy machine |
| Per-request floor | ~0.3 s |
| Capping output | `max_completion_tokens` works; `max_tokens` is ignored |
| `stop` / `n` / `reasoning_effort` | rejected (400) |
| `temperature`, `top_p`, `seed` | honored |
| Quota / cost (on-device) | none |
