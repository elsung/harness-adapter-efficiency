# Running local language models

The fastest setup depends on what you ask it to do. On the Apple M5 Max, one engine generated short Qwen3.6-35B-A3B replies at 232 tokens per second. Another reached 490 on code and read a 32K-token prompt at 5,051 tokens per second. For creative writing, the more useful result came from Qwen3.8-27B. Giving it a clear point to stop thinking improved the answer and cut the wait in half.

This guide covers five hardware classes. Each table gives a starting configuration for chat, coding, long documents, creative writing, and agents. The measurements beside those choices identify the workload whenever we know it. All figures are from our runs except the explicitly labeled estimate for the dual-GPU DDR4 system.

## Reading the results

**Prefill** measures how quickly the engine reads the input. **Decode** measures how quickly it generates tokens afterward. Both use tokens per second, abbreviated **tok/s**. When summarizing a long document, prefill largely determines how long you wait for the response to start. When generating a long piece of code from a short prompt, decode accounts for more of the wait. A figure labeled “at 32K” gives the context length of that measurement.

**Quant** identifies the weight format. **KV** gives the precision of the key-value cache, which holds attention state as the conversation grows. These are separate settings. A blank in the benchmark notes is shown as “unreported” in the tables. The suggested context is 64K for the Qwen families and 32K for the 320B class. For Inkling, 32K is the long-context point we tested. A suggested context of 64K does not establish throughput at 64K.

| Base model family | Architecture | What the measurements cover |
|---|---|---|
| Qwen3.6-35B-A3B | Mixture of experts (MoE) | Short chat, code generation, and prompt processing on both Apple systems |
| Qwen3.8-27B | Dense | Code and short generation on Kapitsa, plus creative writing with controlled thinking on Splash |
| Inkling 2 Mini | 26B looped MoE | Chat, code, and 32K generation, including engine comparisons on both Apple systems |
| Qwen3.8 Flash-Next | Large MoE | The speed and memory trade-off between two weight formats on the M5 Max, plus an older M2 Ultra result |
| GLM-5.3-Flash class | 320B-A18B MoE | Fully resident weights, experts held in system memory, and expert reads from storage |

## Apple M5 Max, 128 GB

Qwen3.6-35B-A3B is the first choice here for interactive work. Kapitsa with 16-bit KV delivered 232 tok/s on short replies and still delivered 229 at 32K. Splash with UD-Q4_K_M and bf16 KV reached 217 on short replies, 490 on code, and 5,051 during 32K prefill. The 229 and 5,051 figures describe different parts of a long conversation. The first tells you how quickly the reply continues. The second tells you how quickly the engine gets through the document you just supplied.

| Use | Family and engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Chat | Qwen3.6-35B-A3B · Kapitsa | Unreported | 16-bit | 64K | Unreported | 232 short, 229 at 32K |
| Coding | Qwen3.6-35B-A3B · Splash | UD-Q4_K_M | bf16 | 64K | Unreported | 490 code |
| Long docs | Qwen3.6-35B-A3B · Splash | UD-Q4_K_M | bf16 | 64K | Unreported | 5,051 prefill at 32K |
| Creative writing | Qwen3.8-27B · Splash | Unreported | Unreported | 64K | High, 2K cap and an end line | Not measured for this setting |
| Agents | Qwen3.6-35B-A3B · Kapitsa | Unreported | 16-bit | 64K | Unreported | Not measured for agent runs |

Qwen3.8-27B reached 245 tok/s on code and 81 on short generation with Kapitsa. Its best writing result came from Splash at high thinking effort, with a 2K-token thinking cap and an explicit end line. It scored 10/12, the highest writing score we measured, and used 2.5–5 times fewer thinking tokens than uncapped runs. One uncapped run spent 20K tokens thinking and returned no answer. For agents, the Qwen3.6 recommendation rests on its consistent short and 32K decode speeds. We have no end-to-end timing for a sequence of tool calls.

Inkling 2 Mini is a 26 GB option in UD-Q4_K_XL. On Splash it reached 112 tok/s on short replies, 169 on code, and 100 at 32K. oMLX ran at about half the Splash speed, and llama.cpp was about 3.5 times slower than Splash. Leave Inkling’s thinking uncapped on Splash. Applying a cap could produce an empty answer.

For Qwen3.8 Flash-Next, the 85 GB UD-Q4_K_XL configuration on Splash is the speed choice at 90–107 tok/s. UD-Q5_K_XL with experts streamed from SSD is the quality-oriented choice at 71–83 tok/s. That range gives the measured speed cost of moving up to the larger format. We did not record a writing-score difference for this pair.

The 320B results below distinguish measurements on a GLM-5.3-Flash-architecture model from runs of the base GLM-5.3-Flash model. At this size, changing the quant can also change where the weights live, which makes the engine choice especially important.

| Model and engine | Weight placement | Measured decode |
|---|---|---|
| Measured on a GLM-5.3-Flash-architecture model · llama.cpp | IQ2_XS, 101 GB, fully on GPU | 36 tok/s short, about 26–34 on writing, 24 at 32K |
| Measured on a GLM-5.3-Flash-architecture model · Metal engine with an expert pool | IQ3_XXS, 139 GB, with experts read from SSD as needed | 13.5–16 tok/s, compared with 5 on llama.cpp at IQ3_XXS |
| Base GLM-5.3-Flash · ds4 | Resident Q2 in the engine’s own GGUF layout | 36 tok/s short, 29.8 at 32K, a measured 26% gain at 32K over llama.cpp |

The 139 GB format exceeds the machine’s unified memory before allowing for context. If you want that format, the expert pool made a substantial difference. If you want resident Q2, check weight compatibility first. ds4 loads only its own GGUF layout.

### DeepSeek V4.1 Flash

Osaurus was the only engine we found that could read this model’s JANG format. At JANGHT1.4, the resident weights use about 1.43 bits per weight. Osaurus reads roughly 189 GB of n-gram (Engram) tables from SSD. The model takes 284 GB on disk, and wired memory peaked at 105 GB on the 128 GB M5 Max.

| Use | Model · engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Short replies and code | DeepSeek V4.1 Flash · Osaurus | JANGHT1.4 | Default | Short | Off | 33 short, 71 code (decode) |
| Long prompts | DeepSeek V4.1 Flash · Osaurus | JANGHT1.4 | Default | 8K | Off | 718 prefill, 37 decode |
| Long prompts | DeepSeek V4.1 Flash · Osaurus | JANGHT1.4 | Default | 32K | Off | 734 prefill, 38 decode |

Qwen3.8 Flash-Next UD-Q4_K_XL on Splash was about three times faster, used less memory and matched DeepSeek on our quality checks. Both scored 6/6 on code. DeepSeek runs, but 105 GB of wired memory leaves too little headroom for daily use on the 128 GB machine. DeepSeek on the M2 Ultra was not measured.

## Apple M2 Ultra, 192 GB

These Splash results used an unofficial M1/M2 port built from source with macOS 27 and Xcode 27. The official Splash build requires M3 or later. The distinction matters when choosing an engine from the table. The measured speeds belong to that port.

| Use | Family and engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Chat | Qwen3.6-35B-A3B · Splash port | Unreported | Unreported | 64K | Unreported | 130 chat |
| Coding | Qwen3.6-35B-A3B · Splash port | Unreported | Unreported | 64K | Unreported | 307 code |
| Long docs | Qwen3.6-35B-A3B · Splash port | Unreported | Unreported | 64K | Unreported | 2,516 prefill at 8K, 124 decode at 32K |
| Creative writing | Inkling 2 Mini · Splash port | Unreported | Unreported | 32K tested | Uncapped | Not measured for writing |
| Agents | Qwen3.6-35B-A3B · Splash port | Unreported | Unreported | 64K | Unreported | Not measured for agent runs |

Inkling gives a same-machine comparison. The Splash port delivered 131 tok/s on code, 90 on chat, and 60 at 32K. oMLX delivered 87, 87, and 43 on the corresponding tests. The two engines were close for short chat. The port’s advantage was easier to see during code generation and at longer context. Inkling is a candidate for writing here, although we have no M2 Ultra writing score for it.

An older run of Qwen3.8 Flash-Next on oMLX reached 65 tok/s on this machine. That is a reference point for the larger family. The older result does not include the workload breakdown available for Qwen3.6 and Inkling.

### Big MoE models

The 192 GB M2 Ultra had about 72 GB available for a model beside another resident workload, or 88 GB when we gave the model more room. All llama.cpp runs used build b12845 with f16 KV, 32K context and thinking off.

| Use | Model · engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Creative writing | GLM-4.5-Air-class 106B MoE · llama.cpp | 66 GB GGUF | f16 | 32K | Off | 49.8 |
| Long replies | Qwen3.8 Flash-Next · oMLX | 4-bit oQ4e with MTP | not measured | not measured | not measured | 65 on roleplay-style writing |
| Coding | Expert-pruned GLM-4.7 218B-A32B · llama.cpp | UD-IQ2_M (86 GB) | f16 | 32K | Off | 23 with 6 experts, 21.3 with 8 |

The best writing result on this machine was measured on a GLM-4.5-Air-architecture model. It scored 9/12, averaged about 257 words per reply and produced no loops in 12 replies. It followed rules and hit exact word counts most consistently, and it fit the 72 GB budget. Qwen needed the 88 GB budget and gave longer replies at about 335 words each, scoring 7/12 with no loops in 12 replies.

The 86 GB expert-pruned GLM-4.7 needed the 88 GB budget. It scored 6/6 on code and 6/12 on writing. To get zero loops in 12 replies, we used DRY with multiplier 0.8, base 1.75, allowed length 2 and range 2048, plus `repeat_penalty` 1.05 over 256 tokens. Six active experts gave the higher speed in the table. Eight was the default.

The 70 GB i1-IQ2_XXS version fit the 72 GB budget and reached 24 tok/s with six experts or 22.1 with eight. Avoid IQ2_XXS for prose. Writing fell to 4/12, four of 12 replies looped, and replies ran to 583–745 words. Unpruned GLM-4.7 was not measured because no 2-bit build fit beside the other workload.

## NVIDIA 2 × 24 GB with 128 GB DDR4

There are no measured 320B runs for this hardware class. With experts in system memory, our **estimate is 4–6 tok/s** on dual-channel DDR4-2400 at about 38 GB/s. The table favors smaller families for interactive work. Its configurations are candidates to test, and all throughput entries remain unmeasured on this system.

| Use | Family and engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Chat | Qwen3.6-35B-A3B · llama.cpp | Q4 candidate | Unreported | 64K | Unreported | Not measured |
| Coding | Qwen3.6-35B-A3B · llama.cpp | Q4 candidate | Unreported | 64K | Unreported | Not measured |
| Long docs | Qwen3.6-35B-A3B · llama.cpp | Q4 candidate | Unreported | 64K | Unreported | Not measured |
| Creative writing | Qwen3.8-27B · llama.cpp | Q4 candidate | Unreported | 64K | High, 2K cap and end line if supported | Not measured |
| Agents | Qwen3.6-35B-A3B · llama.cpp | Q4 candidate | Unreported | 64K | Unreported | Not measured |

One concrete finding changed the memory calculation. Another engine’s configuration had reserved 48 GB of system RAM as hugepages, leaving that memory unavailable to llama.cpp. Installed memory alone would have overstated what the engine could use by 48 GB.

## NVIDIA 3 × 16 GB Blackwell with 128 GB DDR4

The best result here was **28.8 tok/s decode and 760 tok/s prefill at 32K**, measured on a GLM-5.3-Flash-architecture model. The engine used an expert pool and a three-GPU layer split. The IQ2_XXS weights were 94 GB. The configuration used about 15 GB per GPU and 65 GB of system RAM. This was the only tested engine above 8 tok/s on this hardware.

| Use | Family and engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Chat | GLM 320B class · expert-pool engine | IQ2_XXS | Unreported | 32K | Unreported | 28.8 decode, chat not timed separately |
| Coding | GLM 320B class · expert-pool engine | IQ2_XXS | Unreported | 32K | Unreported | Not measured for code |
| Long docs | GLM 320B class · expert-pool engine | IQ2_XXS | Unreported | 32K | Unreported | 760 prefill at 32K |
| Creative writing | GLM 320B class · expert-pool engine | IQ2_XXS | Unreported | 32K | Unreported | Not measured for writing |
| Agents | GLM 320B class · expert-pool engine | IQ2_XXS | Unreported | 32K | Unreported | Not measured for agent runs |

Also measured on a GLM-5.3-Flash-architecture model, llama.cpp reached 6.45 tok/s at IQ3_XXS. tandem.cpp reached 3.3–3.8 tok/s, and its expert arena did not fit at IQ3. The 28.8 and 6.45 figures compare complete configurations with different weight formats. They establish which tested setup was fastest, while leaving open how the engines would compare at the same quant.

## NVIDIA 96 GB workstation card with 96 GB DDR5

For writing, the best documented configuration here used llama.cpp at IQ3_XXS with 17 MoE layers assigned to the CPU and a zero reasoning budget. It delivered about 22–23 tok/s decode, about 480–510 tok/s prefill, and a writing score of 10/12, measured on a GLM-5.3-Flash-architecture model. The CPU’s median temperature under load was about 91 °C.

| Use | Family and engine | Quant | KV | Context | Thinking | Measured tok/s |
|---|---|---|---|---|---|---|
| Chat | GLM 320B class · llama.cpp | IQ3_XXS | Unreported | 32K | Zero budget | About 22–23 decode, chat not timed separately |
| Coding | Base GLM-5.3-Flash · Strata-GLM fork | UD-IQ4_XS | Unreported | 32K | Unreported | 24–25 decode, code not timed separately |
| Long docs | Base GLM-5.3-Flash · Strata-GLM fork | UD-IQ4_XS | Unreported | 32K | Unreported | About 1,000 prefill |
| Creative writing | GLM 320B class · llama.cpp | IQ3_XXS | Unreported | 32K | Zero budget | About 22–23 decode for the configuration |
| Agents | GLM 320B class · llama.cpp | IQ3_XXS | Unreported | 32K | Zero budget | Not measured for agent runs |

At IQ4_XS, llama.cpp paged experts from NVMe and fell to about 16 tok/s, measured on a GLM-5.3-Flash-architecture model. The Strata-GLM fork ran the **base** GLM-5.3-Flash at UD-IQ4_XS and achieved 24–25 tok/s decode with about 1,000 tok/s prefill. Check the tensor format when choosing weights for that fork. It cannot load third-party quants whose mHC tensors use F32.

## GLM-5.3-Flash class across hardware

This is a 320B-A18B MoE. Except for the two rows marked **base**, all benchmark results were measured on a GLM-5.3-Flash-architecture model.

| Hardware | Quant (size) | Engine | Decode tok/s | Thinking setting | Writing |
|---|---|---|---|---|---|
| Apple M5 Max 128 GB | IQ2_XS (101 GB, all on GPU) | llama.cpp | 36 short, ~26–34 writing, 24 at 32K | Off via `--reasoning-budget 0` | 8.25/12 (mean of runs) |
| Apple M5 Max 128 GB | IQ3_XXS (139 GB, exceeds RAM) | Metal expert-pool engine with SSD reads | 13.5–16 (5 in llama.cpp) | Off | 9.25/12 |
| Apple M5 Max 128 GB | **Base**, Q2 in engine’s own layout | ds4 | 36 short, 29.8 at 32K | Off | 9/12 (one run) |
| Apple M2 Ultra 192 GB | No build fit beside the other resident workload | — | not measured | — | not measured |
| NVIDIA 3×16 GB Blackwell + 128 GB DDR4 | IQ2_XXS (94 GB) | CUDA expert-pool engine, layers split across 3 GPUs | 28.8 (prefill 760 at 32K) | Off | 9/12 |
| NVIDIA 3×16 GB Blackwell + 128 GB DDR4 | IQ3_XXS | llama.cpp | 6.45 | Off | not measured |
| NVIDIA 96 GB card + 96 GB DDR5 | IQ3_XXS | llama.cpp, `--n-cpu-moe 17` | 22–23 (prefill 480–510) | Off via `--reasoning-budget 0` | 10/12 |
| NVIDIA 96 GB card + 96 GB DDR5 | IQ4_XS | llama.cpp, experts paged from NVMe | ~16 | Off | Lower than IQ3_XXS |
| NVIDIA 96 GB card + 96 GB DDR5 | **Base**, UD-IQ4_XS | Strata-GLM fork | 24–25 (prefill ~1,000) | Limited via `reasoning_budget_tokens=1` | Not comparable |
| NVIDIA 2×24 GB + 128 GB DDR4 | not measured | — | not measured (estimate 4–6 with experts in RAM) | — | not measured |

`reasoning_effort: none` left thinking enabled on this architecture, and MTP slowed prose generation. On the 128 GB M5 Max, choose fully GPU-resident IQ2_XS for speed or expert-pool IQ3_XXS for writing quality. On a 96 GB NVIDIA card, choose llama.cpp IQ3_XXS with CPU-offloaded experts. Writing scores swing about ±2/12 between individual runs, so compare means from at least three runs.

## Qwen3.8 Flash-Next across hardware

| Hardware | Quant (size) | Engine and settings | Decode tok/s | Notes |
|---|---|---|---|---|
| Apple M5 Max 128 GB | UD-Q4_K_XL (85 GB) | Splash | 90–107 | Speed pick |
| Apple M5 Max 128 GB | UD-Q5_K_XL | Splash, experts streamed from SSD | 71–83 | Quality pick |
| Apple M2 Ultra 192 GB | 4-bit MLX with MTP | oMLX | 65; ~55–62 on roleplay-style writing with a long preset | Writing 7/12 |
| Dual Xeon E5-2680 v2 (AVX only), 504 GB DDR3-1600, 1× RTX 3080 20 GB | UD-IQ4_XS (~94 GB) | Strata 0.1.69 (local CUDA build), DFlash2 draft model (spec 6, draft confidence 0.7), KV int8, `numactl --interleave=all` (+11%), 128K context (32K resident) | 64–68 short, 69.7 sustained; prefill ~1,260 at 4.5K | 19.2 GB VRAM, ~92 GB RAM. UD-IQ3_XXS: 80.4 median. A second, older GPU as expert cache gave 0% gain |
| RTX 5070 Ti + 2× RTX 5080 (48 GB VRAM), 128 GB DDR4 | NVFP4 (~177B pack) | Strata 0.1.59, 3-way layer split, KV int8, MTP spec 4, 32K, thinking off | 105 on writing, 113 at 32K; prefill 1,220 at 8K, 2,294 at 30.5K | Writing 7/12. 95.6% pass on a 30-task coding eval, ~2,055 output tokens per solve. ~15 GB VRAM per GPU |

The old dual-Xeon box shows how far a big MoE goes with lots of slow RAM and a single 20 GB card. A draft model plus NUMA interleaving got it to about 65–70 tok/s.

## Lessons from the runs

**Give thinking a model-specific stopping point.** For Qwen3.8-27B writing on Splash, use high effort, a 2K thinking cap, and an end line. That combination earned 10/12 and halved the wait. Leave Inkling 2 Mini uncapped on Splash. A cap that improved Qwen’s writing caused Inkling to return empty answers.

**Verify that thinking actually stops.** Setting `reasoning_effort` to `none` still allowed thinking into the output, measured on a GLM-5.3-Flash-architecture model. Setting llama.cpp’s `--reasoning-budget` to zero stopped it. Writing scored 10/12 with the zero budget and 4–7/12 when thinking leaked into the answer.

**Test built-in draft heads on your workload.** Multi-token prediction (MTP) sped up code by 35% with 98% draft acceptance and also helped with long summaries. In a prose test where the draft head had drifted during tuning, acceptance fell to 34–51% and generation slowed. With experts in system RAM, enabling MTP made llama.cpp slower overall.

**Estimate expert traffic from usable memory bandwidth.** For experts held in RAM, divide the active expert bytes read per generated token by usable bytes per second. That gives seconds per token. Invert it for an approximate decode rate. Dual-channel DDR4 at about 38 GB/s gives a different estimate from an eight-channel system, even when both have enough capacity to hold the weights.

**Count available RAM before sizing an offload.** Check the memory the intended engine can actually allocate. A hugepages reservation left by another engine removed 48 GB from the available pool on the dual-GPU DDR4 system.

**Allow your hostname when serving Splash beyond localhost.** The Splash server checks the HTTP Host header and rejects requests that arrive under any name other than localhost, so clients reaching it through a LAN or VPN hostname get 403 Forbidden even with a valid API key. Start it with `--allowed-host <that hostname>` and keep the API key required.

**Repeat writing evaluations at least three times.** Individual runs swung by about ±2 points on a 12-point scale. Keep the prompt and scoring criteria fixed across repetitions so a single unusually good ending or missed instruction carries less weight in the comparison.

**Use paragraph counts for prose length.** Asking for a paragraph count improved brief-following from 0.65 to 0.79, reduced length overshoot from 26–30% to 11%, and used 13% fewer tokens, measured on a Qwen3.6-35B-A3B-architecture model. Asking for an exact sentence count hurt the prose.

**Test adapter quality after loading.** An adapter can load on sibling models when their tensor shapes match. Loading confirms that the shapes are compatible. To find out whether it helps, score the same task with the adapter enabled and disabled on each model.