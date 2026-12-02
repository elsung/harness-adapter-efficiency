# Configs: exact settings per setup (2026-12-02)

Generic commands. Model files are public Hugging Face repos; replace paths and ports with your own. Flags are the ones each engine version we used accepts; check `--help` on yours.

## Samplers we used
- **Thinking off (chat, roleplay, most speed tests):** temperature 0.7, top_p 0.8, top_k 20, min_p 0, presence_penalty 1.5, max tokens 2048; request body `{"chat_template_kwargs": {"enable_thinking": false}, "min_p": 0}`.
- **Qwen3.8 thinking on:** Qwen's own thinking settings: temperature 1.0, top_p 0.95, top_k 20, min_p 0. Low temperature makes thinking loops worse.
- **Inkling 2 Mini:** temperature 1.0, top_p 1.0, top_k 0, min_p 0 (Unsloth's recommendation). Set `reasoning_effort` per request: `none` for chat/roleplay, `medium` for agents (the template defaults to `high`).
- **GLM-4.7 REAP on llama.cpp:** add DRY and a repetition penalty in the request body or it loops: `{"dry_multiplier": 0.8, "dry_base": 1.75, "dry_allowed_length": 2, "dry_penalty_last_n": 2048, "repeat_penalty": 1.05, "repeat_last_n": 256}`. `dry_penalty_last_n` must be a number (our llama.cpp build rejected -1).

## M5 Max 128 GB
| setup | engine | model file | KV | key settings |
|---|---|---|---|---|
| chat / general | Kapitsa 0.2.40 | Qwen3.6-35B-A3B, Kapitsa's own 4-bit pack | 16-bit (fixed) | — |
| code / long docs | Splash 1.7.4 | `unsloth/Qwen3.6-35B-A3B-GGUF` UD-Q4_K_M | bf16 | DFlash2 draft (Splash downloads it) |
| smaller model | Kapitsa 0.2.40 | Qwen3.8-27B, Kapitsa's own q4 pack | 16-bit | — |
| best writing | Splash 1.7.4 | `unsloth/Qwen3.8-27B-GGUF` UD-Q4_K_M | bf16 | reasoning effort high, thinking-token budget 2048, end text below |
| efficient mid-size | Splash 1.7.4 | `unsloth/Inkling-2-Mini-GGUF` UD-Q4_K_XL | bf16 | effort medium by default; **no thinking cap** |
| big model, speed | Splash 1.7.4 | `unsloth/Qwen3.8-Flash-Next-GGUF` UD-Q4_K_XL | bf16 | ~85 GB |
| big model, quality | Splash 1.7.4 | `unsloth/Qwen3.8-Flash-Next-GGUF` UD-Q5_K_XL | bf16 | `--expert-memory 64G` (streams the rest of the experts from SSD) |
| very long prompts | oMLX | Qwen3.8 Flash-Next oQ4e-mtp | bf16, TurboQuant off | own instance, RAM-only cache |
| roleplay | Splash 1.7.4 | JoyFox / Anansi / Fable-5 distill GGUFs (mradermacher / BlueNipples i1 quants) | bf16 | thinking off; Writer's Block preset in SillyTavern |
| coding agent (pi-style) | Splash 1.7.4 | `harness-hub/Inkling-2-Mini-pi-adapted-GGUF` merged Q8_0 | bf16 | effort none |
| coding agent, harder jobs | Kapitsa 0.2.37+ | `jongstra/Qwen3.8-27B-pi-adapted-oQ6-bf16-mtp-dflash2-kapitsa` | 16-bit | client sends thinking off |

**Splash examples**
```
splash serve --model unsloth/Qwen3.6-35B-A3B-GGUF:UD-Q4_K_M
splash serve --model unsloth/Qwen3.8-27B-GGUF:UD-Q4_K_M --thinking-token-budget 2048 \
  --thinking-end-text "Okay, I have thought about this enough. Now I will write the answer."
splash serve --model unsloth/Qwen3.8-Flash-Next-GGUF:UD-Q5_K_XL --expert-memory 64G
```

**llama.cpp examples**
```
# Qwen3.6-35B-A3B, 16-bit KV
llama-server -m Qwen3.6-35B-A3B-UD-Q4_K_M.gguf -c 65536 -ctk f16 -ctv f16 -ngl 99

# Qwen3.8-27B + pi harness adapter (agent use, thinking off from the client)
llama-server -m Qwen3.8-27B-UD-Q4_K_M.gguf --lora Qwen3.8-27B-pi-adapted.gguf -c 65536 -ctk f16 -ctv f16 -ngl 99

# Qwen3.8-27B thinking with a capped budget (llama.cpp's own option)
llama-server -m Qwen3.8-27B-UD-Q4_K_M.gguf --reasoning-budget 2048 -c 65536 -ngl 99
```

**oMLX:** per-model settings: KV bf16, TurboQuant off, RAM-only cache (no SSD cache), and `lora_adapter` = the adapter folder when you want a harness adapter.

## M2 Ultra 192 GB
| setup | engine | model file | KV | key settings |
|---|---|---|---|---|
| writing / roleplay | llama.cpp b12845 | GLM-Steam 106B GGUF | f16 | 32k context; Writer's Block; no DRY needed |
| big-model roleplay | llama.cpp b12845 | GLM-4.7 REAP-218B-A32B, Unsloth UD-IQ2_M GGUF | f16 | 6 active experts instead of 8 (a bit faster, same writing score), DRY body above, 32k context |
| Flash-Next | oMLX | Qwen3.8 Flash-Next oQ4e-mtp | bf16 | — |
| Inkling 2 Mini | oMLX 0.8.4 | Inkling-2-Mini oQ4e-mtp | default | send `reasoning_effort` per request |

## Memory and SSD hygiene
- Start a model only with enough free memory that macOS doesn't swap.
- Cap engines' SSD prompt caches (we use 8 GB) or keep them in RAM.
- Large downloads and repacks are what write most to the SSD; inference reads don't wear it.
