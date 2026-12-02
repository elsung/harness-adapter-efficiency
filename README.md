# Harness adapters: same results, far fewer tokens

Hugging Face's **harness adapters** are small LoRAs trained with reinforcement learning *inside one specific coding agent*. We tested them on local hardware to see what they actually buy you. Short answer: **the same pass rate with up to 65% fewer output tokens and up to 63% less wall time**, as long as the adapter matches the agent you run.

Measured 2026-12-02 on an Apple M5 Max (128 GB). Small test set, single runs: treat it as one setup's results, not a benchmark suite.

## What a harness adapter is

- A LoRA (tens of MB) on top of a frozen base model, trained by RL inside one real coding agent (pi, OpenCode or Hermes) on tasks with automatic checks.
- The reward is solving the task, with a small bonus for using fewer tool calls. So the model learns that agent's tools and habits and stops wandering.
- It is for agent work. Keep a plain (no-adapter) setup for chat and creative writing.

## The efficiency gains we measured

6 small repository tasks per run, each in a fresh folder, scored by hidden tests, run through a pi-style coding agent. Thinking off unless noted.

| model · build · engine | thinking | tasks | time | tool calls | output tokens |
|---|---|---:|---:|---:|---:|
| Qwen3.8-27B · base · llama.cpp | off | 6/6 | 518 s | 86 | 9,030 |
| **Qwen3.8-27B · + pi adapter · llama.cpp** | off | 6/6 | **191 s** | **48** | **3,196** |
| Qwen3.8-27B · + OpenCode adapter · llama.cpp | off | **5/6** | 243 s | 66 | 4,102 |
| Qwen3.8-27B · base · llama.cpp | medium | 6/6 | 842 s | 90 | 15,746 |
| Qwen3.8-27B · + super-adapter · llama.cpp | medium | 6/6 | 649 s | 76 | 11,137 |
| Qwen3.8-27B · base · Kapitsa | off* | 6/6 | 108 s | 74 | 8,539 |
| **Qwen3.8-27B · pi merged · Kapitsa** | off | 6/6 | 111 s | 60 | **4,633** |
| Inkling 2 Mini · base · llama.cpp | off | 6/6 | 147 s | 46 | 5,377 |
| **Inkling 2 Mini · + pi adapter · llama.cpp** | off | 6/6 | 136 s | 42 | **4,229** |
| Inkling 2 Mini · base Q4 · Splash | off | 6/6 | 52 s | 54 | 7,546 |
| **Inkling 2 Mini · pi merged Q8_0 · Splash** | off | 6/6 | 55 s | 48 | **5,782** |

\* Kapitsa ignored the agent's "thinking off" for the base model (it still thought ~2k tokens per task); the pi build didn't think at all.

**What it shows**

- **The pi adapter made the agent leaner every time, at the same 6/6.** Qwen3.8-27B on llama.cpp: **-63% time, -44% tool calls, -65% output tokens**. On Kapitsa: -46% tokens. Inkling 2 Mini: -21% to -23% tokens.
- **Fewer tokens is the real win.** On a fast engine the wall time barely moves, but every token saved is context left free and cost saved on long agent jobs.
- **Match the adapter to the agent.** The OpenCode adapter run inside a pi-style agent was slower than the pi adapter and failed a task.
- **The super-adapter** (trained on pi, Hermes and OpenCode, used with thinking on) saved 23% time and 29% tokens against the base at the same thinking level.
- **No damage to normal output:** on a 12-prompt writing check, every adapter stayed within the base model's range.
- **Caveat:** our tasks were easy enough that the base models also passed everything, so this shows efficiency, not higher success. The model cards report success gains on harder benchmarks (below).

What the model cards report (BF16 on vLLM): the Qwen3.8-27B pi adapter raised hard SWE-bench Pro from 39.2% to 64.7% with thinking off, about the base model's high-thinking result with ~4.5x fewer tokens. The OpenCode adapter cut median tokens per task from 31.8k to 3.9k.

See also: [running-local-models.md](running-local-models.md), our measured engine, quant and settings picks per model family and hardware class (Apple M5 Max / M2 Ultra, several NVIDIA setups), for chat, coding, long documents, writing and agents.

## How to use one

### 1. Pick the adapter for your agent

| model | agent | repo |
|---|---|---|
| Qwen3.8-27B | pi (and pi forks) | `harness-hub/Qwen3.8-27B-pi-adapted` (PEFT, GGUF LoRA, merged) |
| Qwen3.8-27B | OpenCode | `harness-hub/Qwen3.8-27B-opencode-adapted` (PEFT + GGUF LoRA) |
| Qwen3.8-27B | pi + Hermes + OpenCode, thinking on | `harness-hub/Qwen3.8-27B-super-adapter` |
| Qwen3.8-27B | pi, merged for Kapitsa | `jongstra/Qwen3.8-27B-pi-adapted-oQ6-bf16-mtp-dflash2-kapitsa` |
| Inkling 2 Mini | pi | `harness-hub/Inkling-2-Mini-pi-adapted` (PEFT, 53 MB) |
| Inkling 2 Mini | pi (GGUF LoRA + merged Q8_0) | `harness-hub/Inkling-2-Mini-pi-adapted-GGUF` |

Rule of thumb: **use the adapter trained for the agent you actually run.** If your agent has none, try the super-adapter, or skip adapters.

### 2. Load it in your engine

**llama.cpp** (run-time LoRA on top of the base GGUF):
```
llama-server -m Qwen3.8-27B-UD-Q4_K_M.gguf \
  --lora Qwen3.8-27B-pi-adapted.gguf \
  -c 65536 -ctk f16 -ctv f16 -ngl 99 --jinja
```
- Several `--lora` flags are allowed; `--lora-scaled <file> <scale>` weights one.
- Only have the PEFT adapter? Convert it with llama.cpp's `convert_lora_to_gguf.py`.

**oMLX** (0.8.4): set the per-model `lora_adapter` setting to the PEFT adapter folder. It is applied at load, and the log shows `LoRA adapter …: N projections` when it is active.

**Engines without run-time LoRA** (Kapitsa, Splash): use a **merged** build of the adapter. Kapitsa loads the merged pi build above by folder path (Kapitsa 0.2.25 or newer). Splash ran the merged Inkling pi Q8_0 GGUF.

### 3. Set up the agent the way the adapter was trained

- **Thinking off** for the pi and OpenCode adapters, sent from the client: `{"chat_template_kwargs": {"enable_thinking": false}}` for Qwen3.8; `reasoning_effort: "none"` for Inkling 2 Mini. Some engines ignore a template default, so send it per request.
- Use the **chat-completions** style API (the pi adapter was trained against it).
- If you do turn thinking on (super-adapter), allow **32k output tokens per call**; a 16k cap cuts reasoning short.
- Point the agent at your local OpenAI-compatible endpoint and keep your normal no-adapter model for chat.

### 4. Check it is working

Run the same few tasks with and without the adapter and compare **tool calls and output tokens per task**. That is where the gain shows first. If they don't drop, check that thinking is really off and that the adapter matches your agent.

## How we tested

- Hardware: Apple M5 Max, 128 GB unified memory.
- Agent: a pi-style coding agent (a fork of pi) in a clean profile, print mode with JSON output.
- Tasks: 5 single-function tasks with hidden tests (expression parser without eval, LRU cache, longest valid parentheses, topological sort with cycle detection, minimum window substring) plus a multi-file bug hunt in a small package. Each task in a fresh folder, 12-minute cap per task.
- Measured per run: tasks passed, wall time, tool calls, turns, output tokens, thinking tokens.
- Base quants: Unsloth UD-Q4_K_M (Qwen3.8-27B) and UD-Q4_K_XL (Inkling 2 Mini) unless noted. Adapter scores on the cards were measured on BF16; lower-bit bases drift further from the trained behaviour, so note the quant you test.

## Sources

The technique and the adapters are Hugging Face's work; the measurements above are ours.

**Research**
- [Harness adapters: Safe RL for efficient agentic development](https://huggingface.co/blog/harness-hub/harness-adapters) (Hugging Face blog, Nov 2026)
- [harness-hub on Hugging Face](https://huggingface.co/harness-hub)

**Model cards** (training details and the reported benchmark numbers)
- [harness-hub/Qwen3.8-27B-pi-adapted](https://huggingface.co/harness-hub/Qwen3.8-27B-pi-adapted)
- [harness-hub/Qwen3.8-27B-opencode-adapted](https://huggingface.co/harness-hub/Qwen3.8-27B-opencode-adapted)
- [harness-hub/Qwen3.8-27B-super-adapter](https://huggingface.co/harness-hub/Qwen3.8-27B-super-adapter)
- [harness-hub/Inkling-2-Mini-pi-adapted](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted)
- [harness-hub/Inkling-2-Mini-pi-adapted-GGUF](https://huggingface.co/harness-hub/Inkling-2-Mini-pi-adapted-GGUF)
- [jongstra/Qwen3.8-27B-pi-adapted-oQ6-bf16-mtp-dflash2-kapitsa](https://huggingface.co/jongstra/Qwen3.8-27B-pi-adapted-oQ6-bf16-mtp-dflash2-kapitsa) (community merged build for Kapitsa)

**Agents**
- pi: [pi.dev](https://pi.dev/) · [github.com/earendil-works/pi](https://github.com/earendil-works/pi)
- OpenCode: [opencode.ai](https://opencode.ai/) · [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode)
- Hermes Agent: [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent)

**Engines**
- llama.cpp: [convert_lora_to_gguf.py](https://github.com/ggml-org/llama.cpp/blob/master/convert_lora_to_gguf.py) · [Introducing GGUF-my-LoRA](https://huggingface.co/blog/ngxson/gguf-my-lora) (PEFT to GGUF, `--lora` / `--lora-scaled`) · [server options](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)
- oMLX: [PR #5449, apply LoRA adapters from model settings](https://github.com/jundot/omlx/pull/5449) · [releases](https://github.com/jundot/omlx/releases)
- Kapitsa: [github.com/nace-ai/kapitsa](https://github.com/nace-ai/kapitsa)

**Benchmark**
- [SWE-Bench Pro leaderboard](https://labs.scale.com/leaderboard/swe_bench_pro) (Scale)
