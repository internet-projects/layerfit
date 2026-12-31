# LayerFit results

LayerFit builds scored against the original model. Gains vary by model and size.

**How to read the tables.** Each heading names the LayerFit version. A percentage means something only next to the
build it was measured against:

- **Uniform** (MLX): same size class, the same bits in every layer.
- **Standard** (GGUF): same layout and size, made with an importance matrix only.
- **Before tuning:** the same file without stage 4, which shows what tuning adds.

The five stages and which build used which are in the [README](README.md#how-layerfit-works-five-stages).

## Qwen4 35B A3B (LayerFit v4.2, December 2026)

GGUF, same layout and size before and after scale tuning. "Eight domains" is a mix of eight kinds of text, each with
equal weight.

| File | Size | KL, eight domains | KL, documents |
|---|---|---|---|
| **LayerFit-Q3_K_XL** | 30.9 GB | **0.0938** (−9.4%) | **0.1072** (−12.3%) |
| **LayerFit-Q2_K_XL** | 28.0 GB | **0.1509** (−16.5%) | **0.1698** (−18.0%) |

The model's own answers also moved closer: 16% lower KL for Q3_K_XL. For Q2_K_XL the difference there is within the
noise of the test.

The same files with an adapter, against our file of the same size without tuned scales:

| Adapter | LayerFit-Q3_K_XL, KL on eight domains | LayerFit-Q2_K_XL, KL on eight domains |
|---|---|---|
| Hermes | 9.3% lower | 15.4% lower |
| pi | 8.5% lower | 15.5% lower |
| OpenCode | 9.9% lower | 15.5% lower |
| omp | 9.1% lower | 16.5% lower |

Builds: [Qwen4](https://huggingface.co/netprojects/Qwen4-35B-A3B-GGUF) ·
[Hermes](https://huggingface.co/netprojects/Qwen4-35B-A3B-hermes-adapted-GGUF) ·
[pi](https://huggingface.co/netprojects/Qwen4-35B-A3B-pi-adapted-GGUF) ·
[OpenCode](https://huggingface.co/netprojects/Qwen4-35B-A3B-opencode-adapted-GGUF) ·
[omp](https://huggingface.co/netprojects/Qwen4-35B-A3B-omp-adapted-GGUF)

## Muse Glimmer 1.5 30B (LayerFit v3 to v4, December 2026)

GGUF, same layout and size:

| File | Size | KL, documents | KL, own answers | Same next token, documents | Same next token, own answers |
|---|---|---|---|---|---|
| IQ2_XXS, standard | 10.7 GB | 0.1410 | 0.2853 | 85.9% | 83.3% |
| **IQ2_XXS, LayerFit** | 10.7 GB | **0.1002** (−29%) | **0.1340** (−53%) | **88.3%** | **90.1%** |
| IQ2_M, standard | 12.3 GB | 0.0842 | 0.1384 | 88.8% | 88.7% |
| **IQ2_M, LayerFit** | 12.3 GB | **0.0709** (−16%) | **0.0977** (−29%) | **90.0%** | **91.5%** |
| IQ3_XXS, standard | 13.1 GB | 0.0540 | 0.1082 | 90.3% | 90.2% |
| **IQ3_XXS, LayerFit** | 13.1 GB | **0.0453** (−16%) | **0.0704** (−35%) | **92.0%** | **92.2%** |
| Q3_K_XL, standard | 14.1 GB | 0.0433 | 0.0853 | 91.6% | 91.1% |
| **Q3_K_XL, LayerFit** | 14.1 GB | **0.0387** (−11%) | **0.0579** (−32%) | **92.3%** | **92.7%** |
| IQ4_XS, standard | 15.7 GB | 0.0246 | 0.0537 | 93.6% | 93.3% |
| **IQ4_XS, LayerFit** | 15.7 GB | **0.0204** (−17%) | **0.0397** (−26%) | **94.8%** | **94.1%** |
| Q4_K_XL, standard | 15.7 GB | 0.0275 | 0.0617 | 93.4% | 91.7% |
| **Q4_K_XL, LayerFit** | 15.7 GB | **0.0223** (−19%) | **0.0427** (−31%) | **94.3%** | **93.6%** |
| Q4_K_M, standard | 16.9 GB | 0.0220 | 0.0573 | 94.0% | 92.7% |
| **Q4_K_M, LayerFit** | 16.9 GB | **0.0184** (−16%) | **0.0383** (−33%) | **94.8%** | **94.5%** |
| Q5_K_M, standard | 18.5 GB | 0.0088 | 0.0272 | 96.5% | 95.8% |
| **Q5_K_M, LayerFit** | 18.5 GB | **0.0070** (−20%) | **0.0186** (−32%) | **97.0%** | **96.0%** |

MLX:

| Build | Size | Same next token, own answers | Same next token, documents |
|---|---|---|---|
| Uniform 4-bit | 17.4 GB* | 90.8% | 84.5% |
| **LayerFit v3.1 4-bit** | 17.4 GB | **94.0%** | **88.4%** |
| **LayerFit 5-bit** | 20.9 GB | **97.1%** | **92.9%** |
| **LayerFit v3 6-bit** | 24.3 GB | **98.1%** | **95.4%** |
| **LayerFit v3.1 3-bit** | 13.9 GB | **88.2%** | **80.7%** |
| **LayerFit v4.4 TCQ 4.5-bit** | 17.6 GB | **97.1%** | **93.1%** |
| **LayerFit v3.1 TCQ 4-bit** | 16.2 GB | **96.0%** | **91.3%** |
| **LayerFit v3.1 TCQ 3.5-bit** | 14.3 GB | **94.2%** | **88.2%** |
| **LayerFit v3.1 TCQ 3-bit** | 12.7 GB | **92.5%** | **85.6%** |
| **LayerFit v3.1 TCQ 2.5-bit** | 10.8 GB | **89.0%** | **81.3%** |
| **LayerFit v3.1 TCQ 2-bit** | 9.2 GB | **83.5%** | **76.6%** |

\* Size with the same vision encoder as the LayerFit build. The language models are the same size, 15.7 GB.

Builds: [MLX 6-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-6bit) ·
[MLX 5-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-5bit) ·
[MLX 4-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-4bit) ·
[MLX 3-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-3bit) ·
[TCQ 4.5-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-4.5bit) ·
[TCQ 4-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-4bit) ·
[TCQ 3.5-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-3.5bit) ·
[TCQ 3-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-3bit) ·
[TCQ 2.5-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2.5bit) ·
[TCQ 2-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit) ·
[GGUF](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF)

## Nemotron Labs Cascade 3 30B A3B (LayerFit v3 to v4.4, December 2026)

GGUF, the same file before and after scale tuning, which includes the experts since v4.3. Size and layout are the same:

| File | Size | KL, documents | KL, own answers | Same next token, documents |
|---|---|---|---|---|
| **LayerFit-Q2_0** | 9.7 GB | 0.3474 → **0.2394** (−31%) | 0.1563 → **0.1036** (−34%) | 75.7% → **80.3%** |
| **LayerFit-Q2_0_M** | 13.8 GB | 0.1866 → **0.1517** (−19%) | 0.0749 → **0.0611** (−18%) | 82.1% → **83.8%** |
| **LayerFit-Q2_0_L** | 16.0 GB | 0.1213 → **0.1047** (−14%) | 0.0425 → **0.0380** (−11%) | 86.1% → **86.9%** |
| **LayerFit-IQ4_NL** | 18.0 GB | 0.0695 → **0.0600** (−14%) | 0.0250 → **0.0218** (−13%) | 89.2% → **89.9%** |
| **LayerFit-Q4_K_XL** | 22.8 GB | 0.0321 → **0.0313** (−3%) | 0.0140 → **0.0133** (−5%) | 92.2% → **92.4%** |

The last two were tuned on 31 December 2026. Tuning gives less as the files get larger.

GGUF against the standard file, same layout and size:

| File | Size | KL, documents | KL, own answers | Same next token, documents | Same next token, own answers |
|---|---|---|---|---|---|
| Q4_K_XL, standard | 22.8 GB | 0.0543 | 0.0230 | 90.3% | 95.4% |
| **Q4_K_XL, LayerFit** | 22.8 GB | **0.0313** (−42%) | **0.0133** (−42%) | **92.4%** | **96.7%** |
| IQ4_NL, standard | 18.0 GB | 0.1180 | 0.0494 | 85.4% | 93.2% |
| **IQ4_NL, LayerFit** | 18.0 GB | **0.0600** (−49%) | **0.0218** (−56%) | **89.9%** | **95.4%** |
| **Q2_0_M, LayerFit** | 13.8 GB | **0.1517** (−84%) | **0.0611** (−87%) | **83.8%** | **93.0%** |

The Q2_0_M standard file with the same layout scores 60.6% and 80.4% same next token. All LayerFit
files are on the [GGUF page](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-GGUF).

MLX:

| Build | Size | Same next token, own answers | Same next token, documents | KL, documents |
|---|---|---|---|---|
| LayerFit 2.5-bit | 13.4 GB | 93.7% | 85.8% | 0.142 |
| **LayerFit v3.1 TCQ 2.5-bit** | 11.4 GB | **94.1%** | **86.8%** | **0.114** |
| LayerFit 2-bit | 11.5 GB | 91.2% | 81.9% | 0.221 |
| **LayerFit v3.1 TCQ 1.75-bit** | 9.1 GB | **91.8%** | **82.4%** | **0.208** |

Builds: [TCQ 2.5-bit](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-LayerFit-TCQ-MLX-2.5bit) ·
[TCQ 1.75-bit](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-LayerFit-TCQ-MLX-1.75bit)

## Gemma 4 31B (LayerFit v4.4 TCQ, December 2026)

| Build | Size | Same next token, own answers | Same next token, documents | KL, own answers | KL, documents |
|---|---|---|---|---|---|
| LayerFit 2.5-bit | 14.1 GB | 88.4% | 64.8% | 0.289 | 1.087 |
| **LayerFit v4.4 TCQ 4-bit** | 16.6 GB | **96.5%** | **85.3%** | **0.026** | **0.234** |
| **LayerFit v4.4 TCQ 3-bit** | 13.0 GB | **93.4%** | **79.0%** | **0.101** | **0.391** |
| **LayerFit v4.4 TCQ 2.5-bit** | 11.1 GB | **90.2%** | **73.7%** | **0.216** | **0.582** |

The 2.5-bit row is the build of 29 December 2026, which replaced the one of 22 December.

Builds: [TCQ 4-bit](https://huggingface.co/netprojects/gemma-4-31B-it-LayerFit-TCQ-MLX-4bit) ·
[TCQ 3-bit](https://huggingface.co/netprojects/gemma-4-31B-it-LayerFit-TCQ-MLX-3bit) ·
[TCQ 2.5-bit](https://huggingface.co/netprojects/gemma-4-31B-it-LayerFit-TCQ-MLX-2.5bit)

## Gemma 4 26B-A4B (LayerFit v4.4 TCQ, December 2026)

Scored with [QuantMark](https://kindlingai.github.io/quantmark/models/gemma4-26b/)'s tool on its 210 public rows, against Google's BF16
release. We ran it ourselves; the results are on the QuantMark board as Community results, not yet verified by QuantMark.

| Build | Download | Average bits | KL | Same next token | GSM8K, of 200 |
|---|---|---|---|---|---|
| **[TCQ 4-bit](https://huggingface.co/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-4bit)** | 14.4 GB | 4.20 | **0.0432** | **92.8%** | 192 |
| **[TCQ 3.5-bit](https://huggingface.co/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-3.5bit)** | 12.6 GB | 3.62 | **0.0623** | **91.4%** | 194 |
| **[TCQ 3-bit](https://huggingface.co/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-3bit)** | 11.1 GB | 3.15 | **0.0929** | **89.6%** | 191 |
| **[TCQ 2.5-bit](https://huggingface.co/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-2.5bit)** | 9.9 GB | 2.77 | **0.1352** | **87.6%** | 191 |

The 2.5-bit build also comes [without the vision encoder](https://huggingface.co/netprojects/gemma-4-26B-A4B-it-LayerFit-TCQ-MLX-2.5bit-text), at 8.8 GB.

## Qwen3.8 27B (LayerFit v4.4 TCQ, December 2026)

Scored the same way, with [QuantMark](https://kindlingai.github.io/quantmark/models/qwen38/)'s tool against Qwen's BF16 release. Also Community results, run by us.

| Build | Download | Average bits | KL | Same next token | GSM8K, of 200 |
|---|---|---|---|---|---|
| **[TCQ 4-bit](https://huggingface.co/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-4bit)** | 14.8 GB | 4.11 | **0.0126** | **94.3%** | 190 |
| **[TCQ 3-bit](https://huggingface.co/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-3bit)** | 11.7 GB | 3.21 | **0.0359** | **91.4%** | 193 |
| **[TCQ 2.5-bit](https://huggingface.co/netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-2.5bit)** | 10.1 GB | 2.71 | **0.0713** | **88.2%** | 192 |

These two tables use a different test from the other tables on this page, so don't compare their numbers across.

## Nemotron Labs Dory 2.0 4B (LayerFit v4.1 and TCQ, December 2026)

MLX, scored at 2 and 4 loops on held-back documents:

| Build | Size | KL, 2 / 4 loops | Same next token, 2 / 4 loops |
|---|---|---|---|
| 4-bit, uniform | 2.42 GB | 0.081 / 0.079 | 86.9% / 87.3% |
| **LayerFit 4-bit** | 2.40 GB | **0.051 / 0.050** (−37% vs uniform 4-bit) | **90.1% / 90.5%** |
| 3-bit, uniform | 1.92 GB | 0.334 / 0.324 | 74.4% / 76.0% |
| **LayerFit 3-bit** | 1.91 GB | **0.258 / 0.266** | **79.7% / 79.6%** |
| **LayerFit TCQ 3-bit** | 1.75 GB | **0.114 / 0.112** (−66% vs uniform 3-bit, −56% / −58% vs LayerFit 3-bit) | **85.2% / 84.9%** |
| **LayerFit TCQ 2.5-bit** | 1.55 GB | **0.192 / 0.189** | **80.7% / 81.2%** |
| **LayerFit TCQ 2-bit** | 1.36 GB | **0.350 / 0.344** | **75.2% / 75.7%** |

Percentages compare with the uniform build of the same bit width. A uniform 2-bit build of this model
(1.43 GB) scores KL 2.42. Builds: [4-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-4bit) · [TCQ 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-3bit) ·
[3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-3bit) · [TCQ 2.5-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-2.5bit) · [TCQ 2-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-2bit)

## MLX builds made before v3

Compared with a uniform MLX build of the same size. These builds used no GPTQ, so their gains are not those of the
current version. LayerFit stayed closer to the original in every
comparison below; the median KL reduction is 41%.

| Model | Size class | Uniform, same next token | LayerFit, same next token | LayerFit KL |
|---|---|---|---|---|
| Qwen3.8-27B | 4-bit | 92.7% | **94.0%** | 38% lower |
| Qwen3.8-27B | 3-bit | 84.4% | **88.6%** | 38% lower |
| Qwen3.8-27B | 2.5-bit | 75.9% | **83.4%** | 52% lower |
| Qwen3.8-27B | 2-bit | 68.2% | **76.7%** | 46% lower |
| Qwen-Concept-27B | 4-bit | 92.6% | **93.9%** | 37% lower |
| Qwen-Concept-27B | 3-bit | 84.4% | **88.6%** | 38% lower |
| Qwen-Concept-27B | 2.5-bit | 75.8% | **83.3%** | 52% lower |
| Qwen-Concept-27B | 2-bit | 68.1% | **76.7%** | 46% lower |
| Arete-27B | 4-bit | 92.5% | **93.7%** | 32% lower |
| Arete-27B | 3-bit | 84.6% | **88.4%** | 37% lower |
| Arete-27B | 2.5-bit | 76.2% | **83.6%** | 55% lower |
| Arete-27B | 2-bit | 68.3% | **77.2%** | 47% lower |
| DaisyRose-27B | 4-bit | 93.0% | **94.0%** | 34% lower |
| DaisyRose-27B | 3-bit | 84.5% | **88.8%** | 39% lower |
| DaisyRose-27B | 2.5-bit | 76.0% | **83.4%** | 52% lower |
| gemma-4-31B-it† | 4-bit | 93.3% | **94.5%** | 27% lower |
| gemma-4-31B-it† | 3-bit | 84.9% | **88.8%** | 41% lower |
| gemma-4-31B-it† | 2.5-bit | 77.5% | **87.1%** | 64% lower |
| Qwen3.6-35B-A3B | 4-bit | 95.1% | **95.2%** | 4% lower |
| Qwen3.6-35B-A3B | 3-bit | 80.4% | **91.1%** | 80% lower |
| Qwen3.6-35B-A3B | 2.5-bit | 82.3% | **85.7%** | 35% lower |
| Qwen3.6-35B-A3B | 2-bit | 73.9% | **75.0%** | 11% lower |
| Hy-MT3-30B-A3B | 4-bit | 90.4% | **91.6%** | 38% lower |
| Hy-MT3-30B-A3B | 3-bit | 81.5% | **86.1%** | 39% lower |
| gemma-4-26B-A4B-it† | 4-bit | 89.3% | **94.2%** | 69% lower |
| gemma-4-26B-A4B-it† | 3-bit | 75.4% | **88.6%** | 78% lower |
| gemma-4-26B-A4B-it† | 2.5-bit | 64.7% | **82.1%** | 69% lower |
| Inkling-2-Mini‡ | 4-bit | 95.9% | **98.6%** | 92% lower |
| Inkling-2-Mini‡ | 3-bit | 95.5% | **95.9%** | 63% lower |
| Inkling-2-Mini‡ | 2.5-bit | 87.5% | **91.0%** | 65% lower |
| gemma-4-12B-it† | 4-bit | 87.3% | **90.2%** | 37% lower |
| Qwen3.5-9B | 3-bit | 77.2% | **84.0%** | 52% lower |
| Ornith-1.5-9B | 4-bit | 87.6% | **90.0%** | 38% lower |
| Ornith-1.5-9B | 3-bit | 72.5% | **80.7%** | 56% lower |
| SenseNova-Loop-9B | 4-bit | 87.5% | **89.1%** | 20% lower |
| SenseNova-Loop-9B | 3-bit | 72.5% | **80.3%** | 53% lower |
| Qwen3.5-4B | 4-bit | 88.4% | **89.7%** | 18% lower |
| Qwen3.5-4B | 3-bit | 72.8% | **79.0%** | 41% lower |
| Nemotron-Dory-1.0-4B | 3-bit | 68.8% | **75.0%** | 41% lower |

Each row uses the same test for both builds. Tests differ between models, so compare within a row. Figures are
from the model cards on Hugging Face, which describe each test.

- For Qwen3.6-35B-A3B 4-bit, 2.5-bit and 2-bit the comparison build is a simple mix of
  bits with the same total size.
- † Measured on chat replies. The 2.5-bit Gemma 4 31B build was also tuned by distillation from the original.
- ‡ Compared with Thinking Machines' own code.

More builds, including fine-tunes that reuse the recipe of their base model:
[all LayerFit builds](https://huggingface.co/models?author=netprojects&search=LayerFit).
