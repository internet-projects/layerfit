# LayerFit™

LayerFit is the NetProjects method for making large models small enough to run on your own computer
while keeping them close to the original. It is a work in progress that improves with each version.
**The current version is v4.3 (27 December 2026).** The [changelog](CHANGELOG.md) explains every version, and
[RESULTS.md](RESULTS.md) has the measured results.

LayerFit builds come in two formats: MLX for Macs with Apple Silicon, and GGUF for llama.cpp.
Most load in standard tools (mlx-lm, mlx-vlm, LM Studio, llama.cpp) with no extra software. The Qwen4 MLX builds
run in oMLX.
The smallest MLX builds, marked **TCQ**, bring their own decoder and load with `trust_remote_code`; see [LayerFit TCQ](#layerfit-tcq-175-to-4-bits).

LayerFit GGUF files so far:

- [Muse Glimmer 1.5 30B](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF), IQ2_XXS to Q5_K_M
- [Nemotron Labs Cascade 3 30B A3B](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-GGUF), Q2_0 to Q4_K_XL
- [Qwen4 35B A3B](https://huggingface.co/netprojects/Qwen4-35B-A3B-GGUF), Q2_K_XL and Q3_K_XL, also with the
  [Hermes](https://huggingface.co/netprojects/Qwen4-35B-A3B-hermes-adapted-GGUF),
  [pi](https://huggingface.co/netprojects/Qwen4-35B-A3B-pi-adapted-GGUF),
  [OpenCode](https://huggingface.co/netprojects/Qwen4-35B-A3B-opencode-adapted-GGUF) and
  [omp](https://huggingface.co/netprojects/Qwen4-35B-A3B-omp-adapted-GGUF) adapters

Each one has `LayerFit` in its file name; the other files in those repos are standard. MLX builds have `LayerFit`
in the repo name. New builds are added all the time:
[all LayerFit builds](https://huggingface.co/collections/netprojects/layerfit-builds-6b0ad24ace6f450872d036e5).

## Built on open research

LayerFit does not start from zero. It combines published ideas with our own work, and we name the sources:

| Idea | Where it comes from | What LayerFit adds |
|---|---|---|
| Rounding with error feedback | GPTQ | Written directly in the MLX and GGUF formats, with refitted scales and a check of every GGUF tensor on held-back text |
| Weighing each weight by its importance | llama.cpp's importance matrix | Our own sample text, including the model's own answers |
| Trellis codes for very small builds | QTIP; format and rounding tool from Sushi | Layer-by-layer calibration, scale tuning, support for mixture-of-experts models, and a decoder for plain MLX |
| Tuning the scales against the original | DWQ in Apple's mlx-lm, with ideas from FITQ 2.0 for the tuning schedule | Applied to TCQ, and to small GGUF files after they are quantized, including the experts of mixture-of-experts models |
| Making sure every expert is covered, and comparing builds in pairs | FITQ | Our own code, for MLX and GGUF |
| Mixed layouts for GGUF | Unsloth's dynamic quants | Our own layouts where none exists. The conversion, importance matrix, rounding and tuning are ours |

The full list, with authors and licenses, is under [Credits](#credits).

## The goal

At the same file size, stay closer to the original model. Every LayerFit build is scored against the
original. A GGUF file carries the LayerFit name only if it scores clearly better than our standard file
of the same layout and size (as a guide, at least 5% lower KL divergence). Otherwise it is published under a
standard name. When a better file replaces one of the same type, the older one moves to the `older-files` branch
of the same repo, so the main page shows the best one.

## What we measure

- **KL divergence** from the original model's predictions. Lower is better. This is the main score.
- **Same next token**: how often the build picks the same next token as the original.
- Both on ordinary documents and on the model's own answers to chat prompts, which is closer to
  real use. All test text is kept separate from the text used to build the file.
- Builds of the same size are compared text by text, on the same passages, with a confidence interval. A small
  difference that could be chance does not count as a gain.
- Before every upload: smoke tests for text, code, tool calls, and images on vision models.

## How LayerFit v4.3 works

Not every build uses every step. The model and the size decide.

1. **Start from the original weights.** Every build starts from the publisher's BF16 release, pinned
   to an exact revision.
2. **Calibrate on sample text.** General text, code, several languages and the model's own answers to chat
   prompts guide the quantization, so it matches real use.
3. **Choose the layout.** MLX: bits per layer group, chosen by measured sensitivity and checked
   against a same-size uniform build. GGUF: per-tensor types start from a published dynamic layout where one
   exists. Where there is none, we start from the layout of a model with the same architecture, or make our own from
   llama.cpp's standard types, and score it as a real file against the original. In mixture-of-experts models, the
   parts every token passes through keep more bits, and the experts carry most of the compression.
4. **Round with error feedback (GPTQ).** Weights are rounded one by one, and each rounding error is
   passed on to the weights not yet rounded, so errors cancel instead of adding up. Each layer is calibrated on
   inputs from the layers already quantized, so it corrects their errors.
5. **Cover every expert.** In a mixture-of-experts model, each token reaches only a few experts. We check that the
   sample text reaches all of them.
6. **Refit and check every GGUF tensor.** After rounding, the block scales are refitted against the real
   output error, and GPTQ can run a second time on the new scales. On sample text held back from fitting, each tensor
   keeps whichever version scores best.
7. **Tune the scales.** The rounded codes, the format and the file size stay fixed. Only the scales are trained for a short time,
   so that the build's next-token predictions move back towards the original's. Used for low-bit MLX, for TCQ and
   for small GGUF files. In mixture-of-experts GGUF files this always covers the parts every token passes through and,
   since v4.3, the experts too where that helps.
8. **Carry the gain over to fine-tunes.** Where an adapter changes only some of the weights, the build takes the tuned
   weights of the base model and quantizes only the changed ones again.
9. **Looped models.** Where the same layers run several times in a row (Nemotron Labs Dory 2.0), they are
   fitted on every pass through the loop, using sample text run at 2 and at 4 loops.
10. **Compare with the original** before publishing, as described above.

## LayerFit TCQ: 1.75 to 4 bits

TCQ is trellis-coded quantization. Normal rounding gives each weight its own code. A trellis codes
weights together, as a path through a table, so the same number of bits describes them more
precisely. That matters most in very small builds. The QTIP paper showed it for language models.

- **Format:** the trellis format and rounding tool come from [Sushi](https://github.com/beamivalice/sushi) (MIT).
- **Our part:** the sample text, layer-by-layer calibration, the scale tuning, and a decoder for plain MLX
  that unpacks the weights on the GPU inside the multiply. It ships inside each model's repo.
- **macOS 27:** every TCQ repo has the decoder fix for Metal 4.1. MLX fixed the same problem first
  ([mlx#4594](https://github.com/ml-explore/mlx/pull/4594)), and [barnabycarter](https://huggingface.co/barnabycarter) brought the fix to our decoder.
- **When to use it:** when memory is tight. Normal LayerFit is simpler and runs in more apps.
- **3-bit:** since v4.1, every 3-bit LayerFit build is also made as TCQ 3-bit, and the TCQ build is published
  when it stays closer to the original (lower KL on held-back text). The normal LayerFit 3-bit stays online
  as the build that needs no extra decoder. Example, Nemotron Labs Dory 2.0 4B: [TCQ 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-3bit)
  (1.75 GB) has KL 0.114 at 2 loops (0.112 at 4), against 0.258 (0.266) for [LayerFit 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-3bit) (1.91 GB). It decodes about 20% slower.

### Where TCQ builds run

| Builds | Run in |
|---|---|
| Muse Glimmer 1.5, full | MLX-VLM, with images; the 3-bit and 2-bit also in oMLX |
| Gemma 4 31B | MLX-VLM, with images |
| Muse Glimmer 1.5, text only | mlx-lm and oMLX for text; MLX-VLM with the vision add-on for images |
| Nemotron Labs Cascade 3 | mlx-lm and oMLX |
| Nemotron Labs Dory 2.0 | mlx-lm |

Each needs `trust_remote_code` switched on. For LM Studio, take a normal LayerFit MLX build; for Ollama, a GGUF file.

### Text-only builds and the vision add-on

For small Macs, some TCQ builds leave out the vision encoder and run text and tool calls in mlx-lm. The vision
encoder is a separate [add-on](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-Vision-MLX): open the same build in MLX-VLM, and the first image downloads and
loads it. First builds: [2.5-bit text](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2.5bit-text) and [2-bit text](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit-text).

## Related: ternary models at 1.75 bits

Some models are released with weights that take only three values, such as PrismML's Ternary Bonsai, LoyalAI's Loyal 6GB
and Microsoft's BitNet. They need no rounding, so they aren't LayerFit builds. Our open-source
[mlx-ternary-pack](https://github.com/internet-projects/mlx-ternary-pack) stores them for MLX at 1.75 bits per weight, with every weight
unchanged. LayerFit TCQ at 1.75 bits is for normal models, which have to be compressed.

## What comes next

LayerFit keeps growing. Next are TCQ builds for more models, and better small builds of mixture-of-experts models. The
[changelog](CHANGELOG.md) says what each version adds.

## Credits

**Research**

- GPTQ: Elias Frantar, Saleh Ashkboos, Torsten Hoefler, Dan Alistarh, "GPTQ: Accurate Post-Training
  Quantization for Generative Pre-trained Transformers", ICLR 2023, [arXiv:2210.17323](https://arxiv.org/abs/2210.17323).
- QTIP: Albert Tseng, Qingyao Sun, David Hou, Christopher De Sa, "QTIP: Quantization with Trellises and Incoherence
  Processing", NeurIPS 2024, [arXiv:2406.11235](https://arxiv.org/abs/2406.11235). The idea only; we use none of its code.

**Projects**

- Trellis format and rounding tool: [Sushi](https://github.com/beamivalice/sushi), © 2026 Theinruj Toranavikrai and David Dalcu, MIT License.
- Scale tuning: based on DWQ in Apple's [mlx-lm](https://github.com/ml-explore/mlx-lm), MIT License.
- Expert coverage, paired comparison and, since v4.2, the tuning schedule for GGUF: inspired by [FITQ](https://github.com/Morrowmake/fitq) and FITQ 2.0
  by Morrowmake (Apache-2.0). The code is our own.
- GGUF layouts: [Unsloth](https://huggingface.co/unsloth)'s dynamic quants.
- Part of the sample text: the calibration sets of [oMLX](https://github.com/jundot/omlx) and FITQ 2.0 (both Apache-2.0). The Qwen4 MLX
  builds also use oMLX's quantizer.
- Formats, runtimes and the importance matrix: [MLX](https://github.com/ml-explore/mlx) (Apple) and [llama.cpp](https://github.com/ggml-org/llama.cpp) (ggml).

NetProjects is not affiliated with any of these projects.

LayerFit™ is a NetProjects trademark. Builds: [huggingface.co/netprojects](https://huggingface.co/netprojects)
· [netprojects.com](https://netprojects.com)
