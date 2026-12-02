# Engines × models on Apple Silicon (2026-12-02)

**Machines:** MacBook Pro M5 Max, 40-core GPU, 128 GB, macOS 26.6; Mac Studio M2 Ultra, 192 GB, macOS 15.5.
**Engines:** Splash 1.7.4, Kapitsa 0.2.40, oMLX 0.8.x, MTPLX 2.13.3, llama.cpp b12845, mlx-lm, Strata, Osaurus.
**Columns:** decode tok/s on a code task / a short reply / at 8k / at 32k; prefill (prompt reading) tok/s at 32k; peak memory; writing = our 12-prompt automatic check. Thinking off. One run per cell.

## M5 Max 128 GB

### Qwen3.6-35B-A3B
| engine · KV · quant | code | short | 8k | 32k | prefill 32k | GB | writing |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Kapitsa · 16-bit · own 4-bit MLX** | 414 | **232** | **271** | **229** | 4,467 | 24.7 | 7/12 |
| **Splash · bf16 · Unsloth UD-Q4_K_M** | **490** | 217 | 261 | 219 | **5,051** | 26.8 | 7/12 |
| Splash · int8 · UD-Q4_K_M | 473 | 219 | 243 | 206 | 5,526 | 26.1 | 6/12 |
| MTPLX · unquantized KV | 204 | 152 | 160 | 119 | 3,514 | 27.7 | 10/12 |
| oMLX tuned · bf16 · oQ6e-mtp | 205 | 146 | 159 | 150 | 4,298 | 36 | 6/12 |
| mlx-lm · 4-bit | 131 | 131 | 123 | 108 | 4,460 | 24.3 | 8/12 |
| llama.cpp · f16 · UD-Q4_K_M | 117 | 117 | 109 | 95 | 2,685 | 48 | 6/12 |

### Qwen3.8-27B
| engine · KV · quant | code | short | 8k | 32k | prefill 32k | GB | writing |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Kapitsa · 16-bit · own q4 MLX** | **245** | 81 | 96 | 75 | 878 | 23.4 | 6/12 |
| Splash · int8 · UD-Q4_K_M | 190 | 86 | 100 | 76 | 922 | 24.4 | 7/12 |
| Splash · bf16 · UD-Q4_K_M | 173 | 68 | 92 | 63 | 869 | 26.2 | 6/12 |
| oMLX tuned · bf16 · oQ8e-mtp | 71 | 38 | 49 | 38 | 758 | 45 | — |
| MTPLX | 59 | 37 | 47 | 37 | 678 | 46.1 | 5/12 |
| mlx-lm · 4-bit | 32 | 32 | 31 | 28 | 776 | 25 | 5/12 |
| llama.cpp · f16 · UD-Q4_K_M | 31 | 30 | 29 | 24 | 529 | 45 | 6/12 |

### Inkling 2 Mini (26B looped MoE)
| engine · setting · quant | code | short | 8k | 32k | prefill 32k | GB | writing |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Splash · effort none · UD-Q4_K_XL** | 169 | 112 | 128 | 100 | 2,371 | 26.0 | 7/12 |
| Splash · effort medium · UD-Q4_K_XL | 159 | 109 | 120 | 89 | 2,162 | 26.0 | 8/12 |
| oMLX 0.8.4 · oQ4e-mtp | 85 | 71 | 75 | 63 | ~2,500 | 22.1 | 5/12 |
| llama.cpp b12845 · UD-Q4_K_XL | 48 | 48 | 45 | 40 | 341 | 38.8 | 4/12 |

Inkling vs Qwen3.8-27B (similar size): ~35% faster chat, 2.7x faster prompt reading, better writing. Vs Qwen3.6-35B-A3B: about half the speed at the same memory, similar writing. llama.cpp's looped-architecture support wasn't merged upstream yet.

### Qwen3.8 Flash-Next (big MoE)
| engine · KV · quant | code | short | 8k | 32k | prefill 32k | GB | writing |
|---|---:|---:|---:|---:|---:|---:|---:|
| **Splash · bf16 · UD-Q4_K_XL** (speed pick) | 193 | 90 | 110 | 107 | 2,131 | 84.6 | 8/12 |
| **Splash · bf16 · UD-Q5_K_XL, experts streamed from SSD** (quality pick) | 94 | 71 | 74 | 83 | 1,887 | 77 | 9/12 |
| Splash · int8 · UD-IQ4_XS | 216 | 101 | 117 | 115 | 2,115 | 67.8 | 9/12 |
| Strata · UD-IQ4_XS v3.1 repack | 147 | 90 | 99 | 96 | 1,804 | 69.6 | 10/12 |
| Kapitsa · own 4-bit pack (106 GB) | 120 | 95 | 98 | 93 | 1,647 | 74 | 7/12 |
| oMLX tuned · bf16 · oQ4e-mtp | 71 | 71 | 62 | 62 | 2,450 | 80 | 8/12 |
| MTPLX | blocked: its packs are 106-170 GB, all held in RAM |

We picked UD-Q4_K_XL for speed over UD-IQ4_XS (slightly faster) because the quant is higher; oMLX stays the choice for very long prompts.

### Roleplay fine-tunes (Qwen3.6-35B base)
| model · engine | short | 32k | GB | writing |
|---|---:|---:|---:|---:|
| JoyFox (i1-Q4_K_M) · Splash | 238 | 229 | 27 | 8/12 |
| JoyFox · Kapitsa import | 193 | 175 | 29 | — |
| JoyFox · llama.cpp | 135 | 88 | 28 | — |
| Anansi IQ4_XS-Q8-Prose · Splash | 229 | 229 | 24.5 | 9/12 |
| Fable-5 distill (complete i1-Q4_K_M) · Splash | 210 | 210 | — | 7/12 |

Fable-5 leaked its thinking until we used a complete GGUF that includes the chat template.

### Others
- **DeepSeek V4.1 Flash** on Osaurus (1.43 bpw + 189 GB of n-gram tables on SSD): 33 tok/s short, 105 GB, 9/12 writing. About 3x slower than Flash-Next, so we dropped it.
- **Ornith 1.5 35B** on oMLX: 155 tok/s short, 3,650 prefill at 32k, 24 GB, 6/12 writing.
- **Two models at once** (oMLX, Flash-Next + Ornith 1.5): 72 → 57 tok/s and 156 → 78 tok/s while both generate; 135 tok/s combined; no memory kills.

## KV cache variants (selected rows)
| model · engine | 16-bit | 8-bit | 4-bit |
|---|---|---|---|
| Qwen3.6-35B · Splash | 217 tok/s, 7/12 | int8: 219, 6/12 | — |
| Qwen3.6-35B · oMLX tuned | 146, 6/12 | affine8: 69 short (130+ at 8k+), 10/12 | TurboQuant 4-bit: 126, 8/12 |
| Flash-Next · Splash (IQ4_XS) | 100, 8/12 | int8: 101, 9/12 | — |
| Flash-Next · oMLX tuned | 71, 8/12 | affine8: 67, 8/12 | TurboQuant 4-bit: 66, 8/12 |
| Qwen3.6-35B · MTPLX | 152, 10/12 | q8: 134, 6/12 | q4: 125, 5/12 |

Our default: 16-bit (bf16/f16) KV for prose. The writing check is a pass/fail screen, so treat 1-2 point differences as noise.

## Thinking caps (Splash, effort high; 12 writing prompts + 5 hard coding tasks)
| model · cap | writing | hard code | thinking tokens avg (writing / code) | longest | s per answer (w / c) | runaways · empty |
|---|---:|---:|---:|---:|---:|---:|
| Qwen3.8-27B · uncapped | 10/12 | 4/5 | 3,572 / 4,472 | 20,000 | 31.8 / 41.9 | 1 · 1 |
| **Qwen3.8-27B · 2k cap** | **10/12** | **5/5** | 1,430 / 904 | 2,064 | **17.6 / 14.1** | 0 · 0 |
| Qwen3.8-27B · 4k cap | 9/12 | 5/5 | 2,128 / 1,451 | 4,112 | 27.5 / 23.2 | 0 · 0 |
| Qwen3.8-27B · 8k cap | 10/12 | 4/5 | 3,075 / 2,228 | 8,208 | 35.1 / 30.5 | 0 · 0 |
| **Inkling · uncapped** | **8/12** | **5/5** | 1,111 / 1,066 | 4,341 | 13.0 / 8.9 | 0 · 0 |
| Inkling · 2k cap | 6/12 | 4/5 | 1,495 / 1,498 | 5,046 | 15.4 / 9.0 | 3 · 3 |
| Inkling · 4k cap | 8/12 | 4/5 | 1,817 / 1,916 | 7,094 | 16.9 / 11.0 | 2 · 2 |
| Inkling · 8k cap | 6/12 | 4/5 | 1,610 / 3,976 | 11,190 | 16.7 / 23.0 | 1 · 1 |

- The cap uses Splash's thinking-token budget plus an end line ("Okay, I have thought about this enough. Now I will write the answer.").
- Qwen3.8-27B with thinking off scored 6/12 on writing; thinking on high lifts it to 10/12, the best writing score we measured.
- On Inkling the cap misfired (thinking ran on to the token limit, empty answer), so leave it uncapped.
- The hardest task (an expression parser without eval) caused every code failure in both models.

## M2 Ultra 192 GB
Splash doesn't run here (it needs an M3 or newer chip and macOS 26.4+).
| model · engine | speed (short / RP) | writing | notes |
|---|---|---:|---|
| Inkling 2 Mini · oMLX 0.8.4 (oQ4e-mtp) | 87 tok/s (43 at 32k), prefill ~1,000 | 7/12 | 16 GB |
| Inkling 2 Mini · llama.cpp (UD-Q4_K_XL) | 32 tok/s (29 at 32k), prefill ~300 | 4/12 | 25 GB |
| Qwen3.8 Flash-Next oQ4e-mtp · oMLX | 65 tok/s | 7/12 | 335 words per reply |
| GLM-Steam 106B · llama.cpp | 49.8 tok/s | 9/12 | best automatic writing score on this Mac |
| GLM-4.7 REAP-218B UD-IQ2_M · llama.cpp (6 experts) | 23 tok/s | 6/12 | needs DRY + repetition penalty (see configs) |
| GLM-4.7 REAP-218B i1-IQ2_XXS · llama.cpp | 24 tok/s | 4/12 | loops 4/12 even with DRY; avoid |

## SSD notes
- After ~3.4 TB written (mostly downloads), the M5 Max SSD reported 0% used, 100% spare, no media errors.
- **Reading** model weights (including Splash's expert streaming for Q5 Flash-Next) doesn't wear the SSD. **Writing** does: swap, and engines' SSD prompt caches. One oMLX test instance wrote ~6 GB of prompt cache per run.
- Low-write setup we use: oMLX with a RAM-only cache; Splash and Kapitsa SSD caches capped at 8 GB; start a model only with enough free memory that nothing swaps.
