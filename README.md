# Local LLMs on Apple Silicon: engines, thinking caps and harness LoRAs (2026-12-02)

What we learned running local models on an **M5 Max (128 GB)** and an **M2 Ultra (192 GB)** over about a week, plus coding-agent tests with Hugging Face's new harness adapters. Everything here was measured by us unless it says "reported". Treat it as one setup's results, not a benchmark suite: one machine per row, small test sets, single runs.

## Top picks (M5 Max 128 GB)
| use | model | engine | speed |
|---|---|---|---|
| chat / general | Qwen3.6-35B-A3B | **Kapitsa** (16-bit KV) | 232 tok/s short, 229 at 32k |
| code / long documents | Qwen3.6-35B-A3B (Unsloth UD-Q4_K_M) | **Splash** (bf16 KV) | 490 tok/s on code, 5,051 tok/s prompt reading at 32k |
| best writing | Qwen3.8-27B (UD-Q4_K_M), **thinking high with a 2k thinking cap** | Splash | 10/12 on our writing check, ~15-20 s per reply |
| efficient mid-size | Inkling 2 Mini (UD-Q4_K_XL) | Splash | 112 tok/s, 26 GB, 7-8/12 writing |
| big model, speed | Qwen3.8 Flash-Next UD-Q4_K_XL | Splash | 90-107 tok/s, 85 GB |
| big model, quality | Qwen3.8 Flash-Next UD-Q5_K_XL, experts streamed from SSD | Splash | 71-83 tok/s |
| roleplay | JoyFox / Anansi / Fable-5 distill (Qwen3.6-35B RP fine-tunes) | Splash | 210-238 tok/s |
| coding agent (pi-style) | Inkling 2 Mini + **pi harness adapter** (merged) | Splash | 6/6 tasks in 55 s |

## Seven things worth knowing
1. **The engine matters as much as the model.** Same Unsloth file, same Mac: Splash ran Qwen3.6-35B at 217 tok/s, llama.cpp at 117. For Inkling 2 Mini, Splash was 2.3x faster than llama.cpp.
2. **Qwen3.8-27B writes much better with thinking on high** (6/12 → 10/12 on our check), but uncapped it once thought for 20,000 tokens and returned nothing. **A 2k thinking cap with an "answer now" line** kept the quality, passed every hard coding task, and halved the wait.
3. **Don't cap Inkling 2 Mini's thinking** (on Splash the cap misfired and returned empty answers). Uncapped it stays lean on its own (~1.1k thinking tokens).
4. **Harness LoRAs make coding agents leaner**: same results with 23-65% fewer tokens, and up to 63% less time. **The adapter has to match the agent it was trained in.** Details: [harness_loras.md](harness_loras.md).
5. **A 4-bit+ Flash-Next fits 128 GB** (UD-Q4_K_XL, 85 GB), and Q5 runs by streaming experts from the SSD. Reading weights doesn't wear the SSD; swap and SSD caches do.
6. **KV cache:** 16-bit KV for prose. int8 KV was within noise on speed for most rows; 4-bit KV variants cost quality on some rows.
7. **M2 Ultra:** Splash needs an M3 or newer chip, so oMLX is usually the fast route there (Inkling 2 Mini: 87 tok/s on oMLX vs 32 on llama.cpp).

## Files
- [engines_apple_silicon.md](engines_apple_silicon.md): engine × model results on both Macs, KV variants, thinking caps, Inkling, Flash-Next, SSD notes.
- [harness_loras.md](harness_loras.md): what harness adapters are, our results, which agent each one matches, how to load them.
- [configs.md](configs.md): exact settings per setup (engine, quant, KV, flags, samplers).

## How we tested
- **Speed:** decode tok/s on a code task, a short reply, and at 8k and 32k context; prompt reading (prefill) at 32k; peak memory.
- **Writing check:** 12 fixed fiction and roleplay prompts with automatic pass rules (word count, point of view and tense, no loops, no meta-talk, the brief followed). It catches broken output; it doesn't judge style.
- **Code:** one function with hidden tests, plus 5 harder tasks with hidden tests (expression parser, LRU cache, longest valid parentheses, topological sort with cycles, minimum window substring).
- **Agent tasks:** 6 small repos run through a pi-style coding agent, scored by hidden tests.
- Thinking off unless noted; same prompts and seed across engines.
