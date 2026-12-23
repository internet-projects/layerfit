# LayerFit results

LayerFit builds scored against the original model. Where a standard build is shown, it has the same
size and was made from the same original weights. Gains vary by model and size.

## Muse Glimmer 1.5 30B (LayerFit v3 and v3.1, December 2026)

GGUF, same layout and size:

| File | Size | KL, documents | KL, own answers | Same next token, own answers |
|---|---|---|---|---|
| Q4_K_XL, standard | 15.7 GB | 0.0275 | 0.0617 | 91.7% |
| **Q4_K_XL, LayerFit v3** | 15.7 GB | **0.0223** (−19%) | **0.0427** (−31%) | **93.6%** |
| Q3_K_XL, standard | 14.1 GB | 0.0433 | 0.0853 | 91.1% |
| **Q3_K_XL, LayerFit v3** | 14.1 GB | **0.0387** (−11%) | **0.0579** (−32%) | **92.7%** |

MLX:

| Build | Size | Same next token, own answers | Same next token, documents |
|---|---|---|---|
| Standard 4-bit | 17.4 GB* | 90.8% | 84.5% |
| **LayerFit v3.1 4-bit** | 17.4 GB | **94.0%** | **88.4%** |
| **LayerFit v3 6-bit** | 24.3 GB | **98.1%** | **95.4%** |
| **LayerFit v3.1 3-bit** | 13.9 GB | **88.2%** | **80.7%** |
| **LayerFit v3.1 TCQ 3-bit** | 12.7 GB | **92.5%** | **85.6%** |
| **LayerFit v3.1 TCQ 2.5-bit** | 10.8 GB | **89.0%** | **81.3%** |
| **LayerFit v3.1 TCQ 2-bit** | 9.2 GB | **83.5%** | **76.6%** |

\* Size with the same vision encoder as the LayerFit build. The language models are the same size, 15.7 GB.

Builds: [MLX 6-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-6bit) ·
[MLX 4-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-4bit) ·
[MLX 3-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-3bit) ·
[TCQ 3-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-3bit) ·
[TCQ 2.5-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2.5bit) ·
[TCQ 2-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit) ·
[GGUF](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF)

## Nemotron Labs Cascade 3 30B A3B (LayerFit v3.1 and TCQ, December 2026)

GGUF, same layout and size:

| File | Size | KL, documents | KL, own answers | Same next token, documents | Same next token, own answers |
|---|---|---|---|---|---|
| Q4_K_XL, standard | 22.8 GB | 0.0543 | 0.0230 | 90.3% | 95.4% |
| **Q4_K_XL, LayerFit** | 22.8 GB | **0.0321** (−41%) | **0.0140** (−39%) | **92.2%** | **96.7%** |
| IQ4_NL, standard | 18.0 GB | 0.1180 | 0.0494 | 85.4% | 93.2% |
| **IQ4_NL, LayerFit** | 18.0 GB | **0.0695** (−41%) | **0.0250** (−49%) | **89.2%** | **95.2%** |
| **Q2_0_M, LayerFit** | 13.8 GB | **0.1866** (−80%) | **0.0749** (−84%) | **82.1%** | **92.3%** |

The Q2_0_M standard file with the same layout scores 60.6% and 80.4% same next token. The LayerFit
Q2_0_L (16.0 GB) and Q2_0 (9.7 GB) files are on the [GGUF page](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-GGUF).

MLX:

| Build | Size | Same next token, own answers | Same next token, documents | KL, documents |
|---|---|---|---|---|
| LayerFit 2.5-bit | 13.4 GB | 93.7% | 85.8% | 0.142 |
| **LayerFit v3.1 TCQ 2.5-bit** | 11.4 GB | **94.1%** | **86.8%** | **0.114** |

Build: [TCQ 2.5-bit](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-LayerFit-TCQ-MLX-2.5bit)

## Nemotron Labs Dory 2.0 4B (LayerFit v4.1 and TCQ, December 2026)

MLX, scored at 2 and 4 loops on held-back documents:

| Build | Size | KL, 2 / 4 loops | Same next token, 2 / 4 loops |
|---|---|---|---|
| 4-bit, standard | 2.42 GB | 0.081 / 0.079 | 86.9% / 87.3% |
| **LayerFit 4-bit** | 2.40 GB | **0.051 / 0.050** (−37% vs standard 4-bit) | **90.1% / 90.5%** |
| 3-bit, standard | 1.92 GB | 0.334 / 0.324 | 74.4% / 76.0% |
| **LayerFit 3-bit** | 1.91 GB | **0.258 / 0.266** | **79.7% / 79.6%** |
| **LayerFit TCQ 3-bit** | 1.75 GB | **0.114 / 0.112** (−66% vs standard 3-bit, −56% / −58% vs LayerFit 3-bit) | **85.2% / 84.9%** |
| **LayerFit TCQ 2.5-bit** | 1.55 GB | **0.192 / 0.189** | **80.7% / 81.2%** |
| **LayerFit TCQ 2-bit** | 1.36 GB | **0.350 / 0.344** | **75.2% / 75.7%** |

Percentages compare with the standard build of the same bit width. A standard 2-bit build of this model
(1.41 GB) scores KL 2.42. Builds: [4-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-4bit) · [TCQ 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-3bit) ·
[3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-3bit) · [TCQ 2.5-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-2.5bit) · [TCQ 2-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-2bit)

## MLX builds made before v3

Compared with a standard MLX build of the same size. LayerFit stayed closer to the original in every
comparison below; the median KL reduction is 41%.

| Model | Size class | Standard, same next token | LayerFit, same next token | LayerFit KL |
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

- **Standard** means the same bits in every layer. For Qwen3.6-35B-A3B 4-bit, 2.5-bit and 2-bit it is a simple mix of
  bits with the same total size.
- † Measured on chat replies. The 2.5-bit Gemma 4 31B build was also tuned by distillation from the original.
- ‡ Compared with Thinking Machines' own code.

More builds, including fine-tunes that reuse the recipe of their base model:
[all LayerFit builds](https://huggingface.co/models?author=netprojects&search=LayerFit).
