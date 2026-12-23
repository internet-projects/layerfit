# LayerFit™

LayerFit is the NetProjects method for making large models small enough to run on your own computer
while keeping them close to the original. It is a work in progress that improves with each version.
**The current version is v4.1 (December 2026).** See [CHANGELOG.md](CHANGELOG.md) for earlier versions and
[RESULTS.md](RESULTS.md) for measured results.

LayerFit builds come in two formats: MLX for Macs with Apple Silicon, and GGUF for llama.cpp.
They load in standard tools (mlx-lm, mlx-vlm, LM Studio, llama.cpp) with no extra software.
The smallest MLX builds, marked **TCQ**, bring their own decoder and load with `trust_remote_code`; see [LayerFit TCQ](#layerfit-tcq-2-to-4-bits).

LayerFit GGUF files so far: [Muse Glimmer 1.5 30B](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF)
(LayerFit files from IQ2_XXS to Q5_K_M) and [Nemotron Labs Cascade 3 30B A3B](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-GGUF)
(LayerFit files from Q2_0 to Q4_K_XL). Each one has `LayerFit` in its file name; the other files in those repos are standard.
MLX builds have `LayerFit` in the repo name. New builds are added all the time:
[all LayerFit builds](https://huggingface.co/collections/netprojects/layerfit-mlx-builds-6b0ad24ace6f450872d036e5). In every same-size comparison in
[RESULTS.md](RESULTS.md), LayerFit stayed closer to the original than the standard build.

This repository documents the method. Our scripts and tuned settings are not public.

## The goal

At the same file size, stay closer to the original model. Every LayerFit build is scored against the
original. A GGUF file carries the LayerFit name only if it scores clearly better than our standard file
of the same size (at least 5% lower KL divergence on documents). Otherwise it is published under a
standard name.

## What we measure

- **KL divergence** from the original model's predictions. Lower is better. This is the main score.
- **Same next token**: how often the build picks the same next token as the original.
- Both on ordinary documents and on the model's own answers to chat prompts, which is closer to
  real use. All test text is kept separate from the text used to build the file.
- Before every upload: smoke tests for text, code, tool calls, and images on vision models.

## How LayerFit v4.1 works

1. **Start from the original weights.** Every build starts from the publisher's BF16 release, pinned
   to an exact revision.
2. **Calibrate on sample text.** General text, code, several languages and the model's own answers to chat prompts guide the
   quantization, so it matches real use.
3. **Choose the layout.** MLX: bits per layer group, chosen by measured sensitivity and checked
   against a same-size uniform build. GGUF: per-tensor types follow Unsloth's published dynamic
   layouts where one exists.
4. **Round with error feedback (GPTQ).** Weights are rounded one by one, and each rounding error is
   passed on to the weights not yet rounded, so errors cancel instead of adding up. Written directly
   in the MLX and GGUF formats.
5. **GGUF additions.** After rounding, the block scales of the main formats are refitted against the
   real output error, then GPTQ runs a second time on the new scales. In MLX and
   GGUF, each layer is calibrated on inputs from the layers already quantized, so it corrects their
   errors.
6. **Check every GGUF tensor.** On sample text held back from fitting, each tensor keeps whichever
   version scores best: standard rounding, GPTQ, refit, or the second pass.
7. **Tune the scales (MLX, 3-bit and 4-bit, and TCQ).** The rounded codes stay fixed. Their scales are trained for a short
   time so that the build's next-token predictions move back towards the original's. Based on DWQ in Apple's mlx-lm.
8. **Looped models.** Where the same layers run several times in a row (Nemotron Labs Dory 2.0), they are
   fitted on every pass through the loop, using sample text run at 2 and at 4 loops.
9. **Compare with the original** before publishing, as described above.

## LayerFit TCQ: 2 to 4 bits

TCQ is trellis-coded quantization. Normal rounding gives each weight its own code. A trellis codes
weights together, as a path through a table, so the same number of bits describes them more
precisely. That matters most in very small builds.

- **Format:** the trellis format and rounding tool come from [Sushi](https://github.com/beamivalice/sushi) (MIT).
- **Our part:** the sample text, layer-by-layer calibration, the scale tuning, and a decoder for plain MLX
  that unpacks the weights on the GPU inside the multiply. It ships inside each model's repo.
- **When to use it:** when memory is tight. Normal LayerFit is simpler and runs in more apps.
- **3-bit:** since v4.1, every 3-bit LayerFit build is also made as TCQ 3-bit, and the TCQ build is published
  when it stays closer to the original (lower KL on held-back text). The normal LayerFit 3-bit stays online
  as the build that needs no extra decoder. Example, Nemotron Labs Dory 2.0 4B: [TCQ 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-3bit)
  (1.75 GB) has KL 0.114 at 2 loops (0.112 at 4), against 0.258 (0.266) for [LayerFit 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-3bit) (1.91 GB). It decodes about 20% slower.

### Where TCQ builds run

| Builds | Run in |
|---|---|
| Muse Glimmer 1.5, full | MLX-VLM, with images; the 3-bit and 2-bit also in oMLX |
| Muse Glimmer 1.5, text only | mlx-lm and oMLX for text; MLX-VLM with the vision add-on for images |
| Nemotron Labs Cascade 3 | mlx-lm and oMLX |
| Nemotron Labs Dory 2.0 | mlx-lm |

Each needs `trust_remote_code` switched on. For LM Studio, take a normal LayerFit MLX build; for Ollama, a GGUF file.

### Text-only builds and the vision add-on

For small Macs, some TCQ builds leave out the vision encoder and run text and tool calls in mlx-lm. The vision
encoder is a separate [add-on](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-Vision-MLX): open the same build in MLX-VLM, and the first image downloads and
loads it. First builds: [2.5-bit text](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2.5bit-text) and [2-bit text](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit-text).

## What comes next

LayerFit keeps growing. Next are TCQ builds for more models and sizes below 2 bits. The
[changelog](CHANGELOG.md) says what each version adds.

## Credits

- GPTQ: Elias Frantar, Saleh Ashkboos, Torsten Hoefler, Dan Alistarh, "GPTQ: Accurate Post-Training
  Quantization for Generative Pre-trained Transformers", ICLR 2023.
- Trellis format and rounding tool: Sushi, © 2026 Theinruj Toranavikrai and David Dalcu, MIT License. Not affiliated with Sushi.
- Scale tuning: based on DWQ in Apple's mlx-lm, MIT License.
- GGUF per-tensor layouts: Unsloth's dynamic quants. Not affiliated with Unsloth.
- Formats and runtimes: MLX (Apple) and llama.cpp (ggml).

LayerFit™ is a NetProjects trademark. Builds: [huggingface.co/netprojects](https://huggingface.co/netprojects)
· [netprojects.com](https://netprojects.com)
