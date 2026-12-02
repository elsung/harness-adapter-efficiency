# Harness LoRAs: tested on an M5 Max (2026-12-02)

## What they are
A **harness adapter** is a small LoRA that Hugging Face trained with reinforcement learning *inside one real coding agent* (pi, OpenCode or Hermes), on tasks with automatic checks. The reward is solving the task, with a small bonus for using fewer tool calls. The base model stays frozen. They're made for agent work, not for chat.

## Adapters (public repos)
| model | adapter | repo |
|---|---|---|
| Qwen3.8-27B | pi | `harness-hub/Qwen3.8-27B-pi-adapted` (PEFT, GGUF LoRA, merged) |
| Qwen3.8-27B | OpenCode | `harness-hub/Qwen3.8-27B-opencode-adapted` (PEFT + GGUF LoRA) |
| Qwen3.8-27B | super-adapter (pi + Hermes + OpenCode) | `harness-hub/Qwen3.8-27B-super-adapter` (rank 96) |
| Qwen3.8-27B | pi, merged for Kapitsa | `jongstra/Qwen3.8-27B-pi-adapted-oQ6-bf16-mtp-dflash2-kapitsa` |
| Inkling 2 Mini | pi | `harness-hub/Inkling-2-Mini-pi-adapted` (53 MB, rank 32) |
| Inkling 2 Mini | pi GGUF (LoRA + merged Q8_0) | `harness-hub/Inkling-2-Mini-pi-adapted-GGUF` |

Reported by the cards (BF16 on vLLM): Qwen3.8-27B pi raised hard SWE-bench Pro from 39.2% to 64.7% with thinking off, about the base model's xhigh-thinking result with ~4.5x fewer tokens. The OpenCode adapter cut median tokens per task from 31.8k to 3.9k.

## Our results
M5 Max 128 GB. Agent: a pi-style coding agent (a fork of pi) in a clean profile. 6 small repo tasks per run, each in a fresh folder, scored by hidden tests. Thinking off unless noted.

| model · build · engine | thinking | tasks | time | tool calls | turns | output tokens | thinking tokens | writing |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| Inkling · base Q4 · Splash | off | 6/6 | 52 s | 54 | 32 | 7,546 | 1,136 | 7/12 |
| Inkling · base Q4 · Splash | medium | 6/6 | 51 s | 48 | 30 | 8,157 | 1,446 | 5/12 |
| **Inkling · pi merged Q8_0 · Splash** | off | 6/6 | 55 s | 48 | 30 | **5,782** | 814 | 5/12 |
| Inkling · base Q4 · llama.cpp | off | 6/6 | 147 s | 46 | 29 | 5,377 | 1,024 | 8/12 |
| Inkling · base + pi LoRA · llama.cpp | off | 6/6 | 136 s | 42 | 27 | **4,229** | 485 | 8/12 |
| 27B · base · Kapitsa | off* | 6/6 | 108 s | 74 | 35 | 8,539 | 2,042 | 5/12 |
| 27B · base · Kapitsa | medium | 6/6 | 108 s | 56 | 29 | 8,447 | 2,280 | 6/12 |
| **27B · pi merged · Kapitsa** | off | 6/6 | 111 s | 60 | 30 | **4,633** | 0 | 6/12 |
| 27B · base · llama.cpp | off | 6/6 | 518 s | 86 | 43 | 9,030 | 0 | 6/12 |
| **27B · base + pi LoRA · llama.cpp** | off | 6/6 | **191 s** | **48** | **25** | **3,196** | 0 | 6/12 |
| 27B · base + OpenCode LoRA · llama.cpp | off | **5/6** | 243 s | 66 | 34 | 4,102 | 0 | 5/12 |
| 27B · base · llama.cpp | medium | 6/6 | 842 s | 90 | 42 | 15,746 | 4,662 | 6/12 |
| 27B · base + super-adapter · llama.cpp | medium | 6/6 | 649 s | 76 | 35 | 11,137 | 3,552 | 5/12 |

\* Kapitsa ignored the agent's "thinking off" for the base model (it still thought ~2k tokens); the pi build didn't think at all.

**What it shows**
- **The pi adapter made the agent leaner every time, with the same 6/6:** 27B on llama.cpp -63% time, -44% tool calls, -65% tokens; 27B on Kapitsa -46% tokens; Inkling -21 to -23% tokens.
- **Our tasks were too easy to show pass-rate gains** (base models also scored 6/6). The gain here is efficiency; harder multi-step tasks would be needed to test the cards' success claims.
- **Match the adapter to the agent.** The OpenCode adapter inside a pi-style agent did worse than the pi adapter and failed a task.
- **The super-adapter** (thinking medium) saved 23% time and 29% tokens against the base at medium.
- **No damage to normal writing:** every adapter stayed within the base range on our writing check (5-8/12).
- **Fastest agents:** Inkling on Splash (~52-55 s for all 6) and the 27B on Kapitsa (~110 s). llama.cpp was 2-8x slower for the same work.

## Which agent each adapter matches
- **pi adapter:** pi and pi forks. Use it with thinking off, as trained.
- **OpenCode adapter:** OpenCode only.
- **Super-adapter:** pi, Hermes and OpenCode, with thinking on. A specialist adapter is better for one agent with thinking off.
- Keep a normal (no-adapter) setup for chat and roleplay: the adapters are trained for agent work.

## How to load them
- **llama.cpp:** base GGUF plus the GGUF LoRA: `llama-server -m Qwen3.8-27B-UD-Q4_K_M.gguf --lora <adapter>.gguf` (several `--lora` allowed; `--lora-scaled <file> <scale>` to weight one). A PEFT adapter can be converted with llama.cpp's `convert_lora_to_gguf.py`.
- **oMLX (0.8.4):** per-model `lora_adapter` setting pointing at the PEFT adapter folder, applied at load; works for Inkling (loaded as a vision model). The log shows "LoRA adapter …: N projections" when it's applied.
- **Kapitsa:** no run-time LoRA. Use a merged build (e.g. the jongstra pi build above, loaded by folder path; Kapitsa 0.2.25 or newer). Send thinking off from the client.
- **Splash:** no run-time LoRA (open feature request). A merged GGUF of a model Splash supports works (we ran the merged Inkling pi Q8_0).
- **Agents:** the pi adapter was trained against the chat-completions style API; allow 32k output tokens per call if you turn thinking on.
