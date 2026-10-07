# Limits & Performance — the numbers

Measured on macOS 27.0 (`26A5425a`), `FoundationModels` 2.0.68, Apple silicon
laptop, on-device `system` tier, 2026-09-06. Absolute timings
are hardware-specific; the shapes and the hard limits are not.

> **Changed on 2.0.68:** the hidden system-prompt overhead fell from ~202 tokens to
> **~54**, which buys back ~150 tokens of usable context. The 8,132-token prompt
> ceiling is unchanged.

---

## 1. Context window: ~8,192 tokens, and ~54 are already spent

There is a hard **prompt-side** ceiling.

| Measurement | Value |
|---|---|
| Largest accepted `prompt_tokens` | **8,132** (8,114 accepted / 8,135 rejected in a fresh binary search) |
| Smallest rejected | 8,133+ |
| Fixed system-prompt overhead | **~54 tokens** (was ~202 on 2.0.62) |
| Usable for your own content | **~8,078 tokens** |
| Implied model context | **8,192** (8,132 accepted + ~60 reserved) |

Overflow is a clean error, not a silent truncation:

```console
$ printf '%s' "$(python3 -c "print(' '.join(['word%d'%i for i in range(2000)]))")" | fm respond
Error: The session's transcript exceeded the model's context size.
```

Note that `fm count-tokens` does **not** clamp — it happily reports 43,299 for an
oversized prompt. The ceiling is enforced at session-build time, not at tokenization.

The overhead is directly visible through `fm serve`: a **one-word** prompt reports
`prompt_tokens: 56` where the raw content is 2 tokens. On 2.0.62 the same probe
reported 204. Whatever `fm` prepends — a system prompt, tool scaffolding, or
both — got roughly 150 tokens shorter, and you still pay for it on every call.

### The budget is not shared with generation

Setting `max_tokens: 1` does **not** buy you a larger prompt. The ceiling sits at
8,132 prompt tokens regardless:

| `max_tokens` | Max accepted `prompt_tokens` |
|---|---|
| unset | 8,132 |
| `1` | 8,132 |

So the check is a prompt-side gate, not a `prompt + completion` budget. (`max_tokens`
is ignored entirely — see [`serve-api.md` §3](serve-api.md).)

### What this means in practice

Roughly **6,000 words** of English, or about 12 pages. Enough for a long document,
not enough for a codebase. For anything larger you must chunk — and each chunk pays
the ~54-token overhead again. That penalty is now small enough that chunk size is
governed by prefill cost rather than framing waste; 1,500–3,000 tokens remains the
sensible range.

---

## 2. Latency and throughput

### Generation

| Metric | Value (2.0.68) | Was (2.0.62) |
|---|---|---|
| Generation rate | **~42–46 tokens/s** | ~47 tokens/s |
| Fixed per-request overhead | **~0.3 s** | ~0.6 s |
| Short greedy completion, warm | **0.26–0.30 s** | 0.37 s |

Measured over three 200-word generations through `fm serve`: 41.9 / 44.6 / 45.7
tok/s. Same order as the previous build (2.0.62) on the same machine; not a controlled comparison.

### Prefill scales, then degrades

Wall-clock for a fixed 3-token reply at increasing prompt sizes:

| `prompt_tokens` | Wall | Effective prefill |
|---:|---:|---:|
| 211 | 0.40 s | — (overhead-dominated) |
| 948 | 0.80 s | ~1,900 tok/s |
| 2,600 | 2.26 s | ~1,330 tok/s |
| 4,283 | 4.67 s | ~980 tok/s |
| 6,424 | 6.72 s | ~1,000 tok/s |

Prefill starts fast and settles to ~1,000 tok/s past ~4,000 tokens — the quadratic
attention cost becoming visible. **A near-full-context request costs ~7 seconds
before the first token appears.**

Practical consequence: at ~1,000–1,900 tok/s prefill against ~44 tok/s generation, prompt
size dominates total latency for anything but the shortest inputs. Trimming context
buys far more than trimming output.

---

## 3. Determinism

| Setting | Behavior |
|---|---|
| `--greedy` (CLI) | deterministic |
| `temperature: 0.0` (serve) | deterministic — 5/5 identical outputs |
| `temperature: 1.0` / `2.0` | varies |

Determinism at `temperature: 0.0` is genuine and worth relying on for extraction
pipelines. Combine with `--schema` for output that is fixed in both shape and
content ([`guided-generation.md`](guided-generation.md)).

---

## 4. Quotas: none

There is **no quota, no rate limit, and no token cost** on the on-device tier. The
only budget is wall-clock.

Quota accounting used to exist for the cloud tier via `fm quota-usage`. That
command was **removed on 2.0.68** along with the `pcc` tier, so `fm` can no longer
report cloud quota at all.

With one tier left, `fm available` exits `0` on a healthy host and the old advice
about chaining probes with `;` rather than `&&` no longer applies:

| Situation | Exit |
|---|---|
| Success | `0` |
| Runtime / validation error | `1` |
| Argument-parser rejection (`--model pcc`) | `64` |

---

## 5. Guardrails

Blocked output surfaces as `[Content blocked by safety guardrails.]`.

Two levels are reachable:

| Level | Status |
|---|---|
| `default` | ✅ |
| `permissive-content-transformations` | ✅ intended for rewrite/transform tasks over user-supplied text |


---

## 6. Summary card

| | |
|---|---|
| Context | 8,192 tokens; **8,132** max prompt; **~54** fixed overhead |
| Usable input | ~8,078 tokens ≈ 6,000 words |
| Generation | ~42–46 tok/s |
| Prefill | ~1,900 tok/s (small) → ~1,000 tok/s (at ceiling) |
| Near-full-context prefill | ~7 s to first token |
| Per-request floor | ~0.3 s |
| `max_tokens` | ignored |
| `stop` / `n` / `reasoning_effort` | rejected (400) |
| `temperature` | honored; `0.0` deterministic |
| Quota / cost (on-device) | none |
