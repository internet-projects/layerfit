# LayerFit results

LayerFit builds scored against the original model. Where a standard build is shown, it has the same
size and was made from the same original weights. Gains vary by model and size.

## Muse Glimmer 1.5 30B (LayerFit v3, December 2026)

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
| **LayerFit v3 4-bit** | 17.4 GB | **93.1%** | **87.9%** |
| **LayerFit v3 6-bit** | 24.3 GB | **98.1%** | **95.4%** |
| **LayerFit v3 3-bit** | 13.9 GB | **85.5%** | **79.3%** |

\* Size with the same vision encoder as the LayerFit build. The language models are the same size, 15.7 GB.

Builds: [MLX 6-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-6bit) ·
[MLX 4-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-4bit) ·
[MLX 3-bit](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-MLX-3bit) ·
[GGUF](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF)

Earlier models were built with LayerFit v1 or v2; their cards on Hugging Face show their own tables.
