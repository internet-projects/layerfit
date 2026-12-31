# LayerFit™

LayerFit is the NetProjects method for making large models small enough to run on your own computer
while keeping them close to the original. It works in five stages: prepare, allocate, round, tune and check.
It is a work in progress that improves with each version.
**The current version is v4.4 (29 December 2026).** The [changelog](CHANGELOG.md) explains every version, and
[RESULTS.md](RESULTS.md) has the measured results.

LayerFit builds come in two formats: MLX for Macs with Apple Silicon, and GGUF for llama.cpp.
Most load in standard tools with no extra software: mlx-lm, MLX-VLM, oMLX, LM Studio or llama.cpp, depending on the build.
For the Qwen4 MLX builds, use oMLX.

**What TCQ is.** The smallest MLX builds are marked **TCQ**, trellis-coded quantization. It codes weights together instead of one by one, so a small build stays closer to the original.
The easiest way to run them is [mlx-tcq](https://github.com/internet-projects/mlx-tcq), our small open source package for Macs: [how to run them](#where-tcq-builds-run), [how TCQ works](#layerfit-tcq-175-to-4-bits), [all credits](#credits).

**What GPTQ is.** The other builds are mostly rounded with **GPTQ**, a published method that passes each rounding error on to the weights not yet rounded: [how LayerFit uses GPTQ](#gptq-in-layerfit).

LayerFit GGUF files so far:

- [Muse Glimmer 1.5 30B](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-GGUF), IQ2_XXS to Q5_K_M
- [Nemotron Labs Cascade 3 30B A3B](https://huggingface.co/netprojects/Nemotron-Labs-Cascade-3-30B-A3B-GGUF), Q2_0 to Q4_K_XL
- [Qwen4 35B A3B](https://huggingface.co/netprojects/Qwen4-35B-A3B-GGUF), Q2_K_XL and Q3_K_XL, also with the
  [Hermes](https://huggingface.co/netprojects/Qwen4-35B-A3B-hermes-adapted-GGUF),
  [pi](https://huggingface.co/netprojects/Qwen4-35B-A3B-pi-adapted-GGUF),
  [OpenCode](https://huggingface.co/netprojects/Qwen4-35B-A3B-opencode-adapted-GGUF),
  [omp](https://huggingface.co/netprojects/Qwen4-35B-A3B-omp-adapted-GGUF) and
  [dsh](https://huggingface.co/netprojects/Qwen4-35B-A3B-dsh-adapted-GGUF) adapters

Each one has `LayerFit` in its file name; the other files in those repos are standard. MLX builds have `LayerFit`
in the repo name. New builds are added all the time:
[all LayerFit builds](https://huggingface.co/collections/netprojects/layerfit-builds-6b0ad24ace6f450872d036e5).

## How LayerFit works: five stages

Every build goes through the same stages in the same order. The format, the size and the model decide which
variant is used at each stage. Stage 4 is used only where it helps, mainly at 4 bits and below.

| Stage | What happens | Variants |
|---|---|---|
| **1. Prepare** | Take the original weights and the sample text | |
| **2. Allocate** | Decide how many bits each part gets. This fixes the file size | Uniform, searched (MLX), or taken from a layout (GGUF) |
| **3. Round** | Give every weight its code | GPTQ, or trellis codes (TCQ) for small MLX builds |
| **4. Tune** | Train only the scales, against the original | Mainly 4 bits and below |
| **5. Check** | Compare the finished file with the original | |

After stage 2 the file size no longer changes. Stages 3 and 4 only bring the build closer to the original.

In our tests stage 3 gives most of the gain, and stage 4 adds most in the smallest files. With GPTQ, simple
uniform bits did at least as well as a searched layout on both models we tested.

### 1. Prepare

A build starts from the publisher's original release, pinned to an exact revision. This is BF16 unless the publisher
ships only quantized weights. The sample text mixes general text, code, several languages and the model's own answers
to chat prompts, so it matches real use. The text we test on is kept separate.

### 2. Allocate

- **Uniform:** the same bits in every layer.
- **Searched (MLX):** we compress each part on its own, measure how much the output changes, and give more bits where it
  matters most. The result is checked against a uniform build of the same size.
- **Taken from a layout (GGUF):** we start from a published dynamic layout where one exists. Where there is none, we start
  from the layout of a model with the same architecture, or make our own from llama.cpp's standard types, and score it as
  a real file against the original.

### 3. Round

- **GPTQ** is the normal choice. Weights are rounded in order, and each rounding error is passed on to the weights not yet
  rounded, so errors cancel instead of adding up. Each layer is calibrated on inputs from the layers already quantized.
  In GGUF files the block scales are then refitted, GPTQ can run a second time on the new scales, and each tensor keeps
  the version that scores best on text held back from fitting. More in [GPTQ in LayerFit](#gptq-in-layerfit).
- **TCQ** is for small MLX builds, from 1.75 to 4.5 bits. It codes weights together instead of one by one; see
  [LayerFit TCQ](#layerfit-tcq-175-to-4-bits). At 3 bits we make both, and publish the TCQ build when it is closer to the
  original.

### 4. Tune

The rounded codes, the format and the file size stay fixed. Only the scales are trained for a short time, so that the
build's predictions move back towards the original's. Used for low-bit MLX, for TCQ and for some GGUF files of about 4 bits and below.

### 5. Check

The finished file is scored against the original, next to a build of the same size, as described under
[What we measure](#what-we-measure).

### Three kinds of model that need something extra

These add to a stage. They are not extra stages.

- **Mixture-of-experts models.** Stage 1: we check that the sample text reaches every expert. Stage 2: the parts every
  token passes through keep more bits, and the experts carry most of the compression. Stage 3: each expert is calibrated on
  the tokens that reach it. Stage 4: in GGUF files the scales of the shared parts are tuned and, since v4.3, those of the
  experts too where that helps.
- **Looped models** (Nemotron Labs Dory 2.0). Stage 3 uses every pass through the loop, on text run at 2 and at 4 loops.
- **Fine-tunes.** Where an adapter changes only some of the weights, the build takes the tuned weights of the base model
  and quantizes only the changed ones again.

## Which build used what

LayerFit has improved with each version, so older builds did not go through everything above.

| Builds | Version | 2. Allocate | 3. Round | 4. Tune |
|---|---|---|---|---|
| **MLX** | | | | |
| Builds made before v3, such as Qwen3.8 27B | 1 to 2 | searched | each weight on its own | no, except Gemma 4 31B 2.5-bit |
| Muse Glimmer 3 and 4-bit | 3.1 | uniform | GPTQ | yes |
| Muse Glimmer 5 and 6-bit | 3 to 3.1 | uniform | GPTQ | no |
| Muse Glimmer TCQ 2, 2.5, 3 and 3.5-bit | 3.1 | uniform | TCQ | yes |
| Muse Glimmer TCQ 4-bit | 3.1 | uniform | TCQ | no |
| Muse Glimmer TCQ 4.5-bit | 4.4 | uniform | TCQ | yes |
| Gemma 4 31B TCQ 2.5, 3 and 4-bit | 4.4 | uniform | TCQ | yes |
| Gemma 4 26B-A4B TCQ 2.5, 3, 3.5 and 4-bit | 4.4 | experts at the build's rate, attention and dense MLP at 4-bit | TCQ, each expert on its own tokens | yes |
| Qwen3.8 27B TCQ 4, 3 and 2.5-bit | 4.4 | searched | TCQ | yes |
| Cascade 3, 2 and 2.5-bit | 3 | experts low, rest 8-bit | GPTQ | no |
| Cascade 3 TCQ | 3.1 | experts low, rest 8-bit | TCQ | no |
| Dory 2.0, 3 and 4-bit | 4 to 4.1 | searched | GPTQ, every loop pass | no |
| Dory 2.0 TCQ | 4 to 4.1 | uniform | TCQ, every loop pass | no |
| **GGUF** | | | | |
| Muse Glimmer IQ2_XXS | 4 | Unsloth's layout | GPTQ | yes |
| Muse Glimmer, other sizes | 3 to 4 | Unsloth's layout; llama.cpp's for Q4_K_M | GPTQ | no |
| Cascade 3 Q4_K_XL and IQ4_NL | 3, tuned since 31 December | sister model's layout; llama.cpp's for IQ4_NL | GPTQ | yes, experts too |
| Cascade 3 Q2_0, Q2_0_M and Q2_0_L | 4.3 | our own layout | GPTQ | yes, experts too |
| Qwen4 Q2_K_XL and Q3_K_XL | 4.2 | Unsloth's layout, shared parts 8-bit | importance matrix | yes, shared parts |

The model card of each build has the details.

## What we measure

- **KL divergence** from the original model's predictions. Lower is better. This is the main score.
- **Same next token**: how often the build picks the same next token as the original.
- Both on ordinary documents and on the model's own answers to chat prompts, which is closer to
  real use. All test text is kept separate from the text used to build the file.
- Builds of the same size are compared text by text, on the same passages, with a confidence interval. A small
  difference that could be chance does not count as a gain.
- Before every upload: smoke tests for text, code, tool calls, and images on vision models.

Our results compare a build with one of three things. A percentage means something only next to the one it was
measured against:

- **Uniform:** same size, the same bits in every layer (MLX).
- **Standard file:** same layout and size, made with an importance matrix only (GGUF).
- **Before a stage:** the same build without that stage, which shows what the stage adds.

**When a file gets the LayerFit name.** A GGUF file carries the LayerFit name only if it scores clearly
better than our standard file of the same layout and size (as a guide, at least 5% lower KL divergence). Otherwise it is published under a
standard name. When a better file replaces one of the same type, the older one moves to the `older-files` branch
of the same repo, so the main page shows the best one.

## GPTQ in LayerFit

GPTQ is the rounding method behind most LayerFit builds since v3. It was created by Elias Frantar and
others ([paper](https://arxiv.org/abs/2210.17323)), and LayerFit builds on it with its own way of fitting models in the MLX and GGUF formats.

**The idea.** Normal rounding moves every weight to its nearest code and ignores the damage. GPTQ rounds the weights of a
layer in order. After each step it adjusts the weights that are still free, so that the layer's output on real text stays as
close as it can. The file format does not change, so these builds run in standard apps.

**What LayerFit does around it**

- Each layer is fitted on the output of the layers already rounded, as it will be in the finished build.
- The sample text mixes general text, code, several languages and the model's own answers. If the model
  expects a start token, the text begins with it.
- In GGUF files the block scales are fitted again after rounding, and each tensor keeps the version that does best on
  text held back from fitting.
- In mixture-of-experts models each expert is fitted on the tokens that reach it.

**GPTQ or TCQ?** They are two ways to do stage 3. TCQ also passes its rounding errors on; what it adds is a finer code.

| | GPTQ | TCQ |
|---|---|---|
| Formats | MLX and GGUF | MLX |
| Runs in | standard apps, with no extra software | mlx-tcq, or an app that can load the decoder in the repo |
| Best for | 4 bits and up, and any app | the closest build when memory is tight |
| Muse Glimmer 1.5 30B, 4-bit | 17.4 GB, same next token 94.0% | 16.2 GB, same next token 96.0% |
| Muse Glimmer 1.5 30B, 3-bit | 13.9 GB, same next token 88.2% | 12.7 GB, same next token 92.5% |

"Same next token" is on the model's own answers. The full tables are in [RESULTS.md](RESULTS.md).

**Chosen by testing.** We keep what brings the whole model closer to the original. Qwen4 35B A3B stayed closer without GPTQ in our
tests, and its GGUF files use an importance matrix and tuned scales. We also tested two additions to GPTQ on large models: a correction for the errors of
earlier layers, and choosing the block scales during the rounding. The simpler recipe did as well, so we kept it.

<a id="layerfit-tcq-175-to-4-bits"></a>

## LayerFit TCQ: 1.75 to 4.5 bits

TCQ is trellis-coded quantization. Normal rounding gives each weight its own code. A trellis codes
weights together, as a path through a table, so the same number of bits describes them more
precisely. That matters most in very small builds. Above 4 bits the format uses a larger code table; the first such build is
Muse Glimmer 4.5-bit.

The method goes back to 1990 (Marcellin and Fischer), and the [QTIP](https://arxiv.org/abs/2406.11235) paper brought it to
language models. Our builds use the STQ format. The sources of the format, the tool and the ideas are under [Credits](#credits).

- **Our part:** our own mix of sample text (its sources are under [Credits](#credits)), builds for more models, and a decoder for plain MLX that unpacks the
  weights on the GPU inside the multiply. It ships inside each model's repo, and as the open package [mlx-tcq](#mlx-tcq-one-command-for-tcq-builds).
- **macOS 27:** every TCQ repo has the decoder fix for Metal 4.1. MLX fixed the same problem first
  ([mlx#4594](https://github.com/ml-explore/mlx/pull/4594)), and [barnabycarter](https://huggingface.co/barnabycarter) brought the fix to our decoder.
- **When to use it:** when memory is tight. Normal LayerFit is simpler and runs in more apps.
- **3-bit:** since v4.1, every 3-bit LayerFit build is also made as TCQ 3-bit, and the TCQ build is published
  when it stays closer to the original (lower KL on held-back text). The normal LayerFit 3-bit stays online
  as the build that needs no extra decoder. Example, Nemotron Labs Dory 2.0 4B: [TCQ 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-TCQ-MLX-3bit)
  (1.75 GB) has KL 0.114 at 2 loops (0.112 at 4), against 0.258 (0.266) for [LayerFit 3-bit](https://huggingface.co/netprojects/Nemotron-Labs-Dory2.0-4B-LayerFit-MLX-3bit) (1.91 GB). It decodes about 20% slower.

### mlx-tcq: one command for TCQ builds

[mlx-tcq](https://github.com/internet-projects/mlx-tcq) is our open source package (MIT) for running trellis-coded models on Macs with Apple Silicon. It teaches
[MLX-VLM](https://github.com/Blaizzy/mlx-vlm) to read them, so text, images, chat and an OpenAI-style server work with
the usual options. The decoder is in the package, so the models run without `trust_remote_code`.

With Python 3.10 or newer:

```bash
pip install git+https://github.com/internet-projects/mlx-tcq
mlx-tcq chat --model netprojects/Qwen3.8-27B-LayerFit-TCQ-MLX-2.5bit
```

- **Faster with a drafter.** Add `--draft-model auto` (version 0.2 or newer). A small extra model guesses the next tokens and the build
  checks every one. On a MacBook Pro M5 Max, the Qwen3.8 27B 2.5-bit build writes code at 86 tokens per second instead of 44, and prose
  at 67. It takes about 2 GB more memory. The gain depends on the model; [all speeds](https://github.com/internet-projects/mlx-tcq#faster-with-a-drafter).
- **Other formats too.** It also runs trellis models from other projects, in Sushi's STQ and in EXL3. FITQ 2.0 is experimental.
- **Less memory for Qwen4.** Since version 0.2.1, Qwen4's large n-gram table stays on disk in most builds. With a 4-bit table that saves about 12 GB of memory.
- **LayerFit builds it runs:** Gemma 4 31B and 26B-A4B, Muse Glimmer 1.5, Qwen3.8 27B and Nemotron Labs Cascade 3. Dory 2.0 and
  the text-only builds use the decoder in their own repo, as below.

### Where TCQ builds run

| Builds | Text | Images |
|---|---|---|
| Muse Glimmer 1.5, full | mlx-tcq, MLX-VLM, oMLX | mlx-tcq, MLX-VLM |
| Gemma 4 31B and 26B-A4B | mlx-tcq, MLX-VLM, oMLX | mlx-tcq, MLX-VLM |
| Qwen3.8 27B | mlx-tcq, MLX-VLM, oMLX | mlx-tcq, MLX-VLM |
| Nemotron Labs Cascade 3 | mlx-tcq, mlx-lm, oMLX | |
| Nemotron Labs Dory 2.0 | mlx-lm; oMLX for the 3-bit | |
| Gemma 4 26B-A4B 2.5-bit, text only | mlx-lm, MLX-VLM, oMLX | |
| Muse Glimmer 1.5, text only | mlx-lm, oMLX | MLX-VLM, with the vision add-on |

All need a Mac with Apple Silicon. Outside mlx-tcq, switch on `trust_remote_code`. For LM Studio, take a normal LayerFit MLX build; for Ollama or llama.cpp, a GGUF file. No Mac? Take a GGUF file, for llama.cpp or Ollama.

Without mlx-tcq, text in mlx-lm:

```bash
pip install mlx-lm
mlx_lm.generate --model netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit-text --trust-remote-code --max-tokens 4096 --prompt "Explain how a hash map works."
```

Text and images, in MLX-VLM:

```bash
pip install -U "mlx-vlm>=0.8.6"
mlx_vlm.generate --model netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit --trust-remote-code --max-tokens 2048 --image photo.jpg --prompt "What is in this picture?"
```

Both have a server with an OpenAI-style API: `mlx_lm.server` and `mlx_vlm.server`, with the same `--model` and `--trust-remote-code`.

### Text-only builds and the vision add-on

For small Macs, some TCQ builds leave out the vision encoder and run text and tool calls in mlx-lm. The vision
encoder is a separate [add-on](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-Vision-MLX): open the same build in MLX-VLM, and the first image downloads and
loads it. First builds: [2.5-bit text](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2.5bit-text) and [2-bit text](https://huggingface.co/netprojects/Muse-Glimmer-1.5-30B-LayerFit-TCQ-MLX-2bit-text).

## Built on open research

LayerFit combines the best published ideas we know with our own work. These are the sources:

| Idea | Where it comes from | What LayerFit adds |
|---|---|---|
| Rounding with error feedback | GPTQ | Written directly in the MLX and GGUF formats, with refitted scales and a check of every GGUF tensor on held-back text |
| Weighing each weight by its importance | llama.cpp's importance matrix | Our own sample text, including the model's own answers |
| Trellis codes for very small builds | Trellis-coded quantization (1990), QTIP, the STQ format | Our own mix of calibration text, builds for more models, and a decoder for plain MLX, inside each model's repo and in our open package mlx-tcq |
| Tuning the scales against the original | DWQ in Apple's mlx-lm, with ideas from FITQ 2.0 for the tuning schedule | Applied to TCQ, and to small GGUF files after they are quantized, including the experts of mixture-of-experts models |
| Making sure every expert is covered, and comparing builds in pairs | FITQ | Our own code, for MLX and GGUF |
| Mixed layouts for GGUF | Unsloth's dynamic quants | Our own layouts where none exists. The conversion, importance matrix, rounding and tuning are ours |

The full list, with authors and licenses, is under [Credits](#credits).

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
- Trellis-coded quantization: Michael W. Marcellin, Thomas R. Fischer, "Trellis Coded Quantization of Memoryless and
  Gauss-Markov Sources", IEEE Transactions on Communications 38(1), 1990, [doi:10.1109/26.46532](https://doi.org/10.1109/26.46532).
- QTIP: Albert Tseng, Qingyao Sun, David Hou, Christopher De Sa, "QTIP: Quantization with Trellises and Incoherence
  Processing", NeurIPS 2024, [arXiv:2406.11235](https://arxiv.org/abs/2406.11235). The idea only; we use none of its code.
- QuIP and QuIP#, the work QTIP builds on (rotating the weights before rounding, and the error feedback used with it):
  Jerry Chee, Yaohui Cai, Volodymyr Kuleshov, Christopher De Sa, [arXiv:2307.13304](https://arxiv.org/abs/2307.13304);
  Albert Tseng, Jerry Chee, Qingyao Sun, Volodymyr Kuleshov, Christopher De Sa, [arXiv:2402.04396](https://arxiv.org/abs/2402.04396).

**Projects**

- STQ, the trellis format, and its rounding tool: [Sushi](https://github.com/beamivalice/sushi), © 2026 Theinruj Toranavikrai and David Dalcu, MIT License.
  Its rounding procedure follows [ExLlamaV3](https://github.com/turboderp-org/exllamav3) and the EXL3 format, © 2025 Turboderp, MIT License.
  Sushi also offers calibration on quantized layers, scale tuning for some models and mixture-of-experts support.
- Metal 4.1 (macOS 27) fix in our decoder: brought over by [barnabycarter](https://huggingface.co/barnabycarter), after [mlx#4594](https://github.com/ml-explore/mlx/pull/4594).
- Scale tuning: based on DWQ in Apple's [mlx-lm](https://github.com/ml-explore/mlx-lm), MIT License.
- Expert coverage, paired comparison and, since v4.2, the tuning schedule for GGUF: inspired by [FITQ](https://github.com/Morrowmake/fitq) and FITQ 2.0
  by Morrowmake (Apache-2.0). The code is our own.
- GGUF layouts: [Unsloth](https://huggingface.co/unsloth)'s dynamic quants.
- Part of the sample text: the calibration sets of [oMLX](https://github.com/jundot/omlx) and FITQ 2.0 (both Apache-2.0). The Qwen4 MLX
  builds also use oMLX's quantizer.
- mlx-tcq runs on [MLX-VLM](https://github.com/Blaizzy/mlx-vlm). Its other formats and their licenses are listed in its [notice](https://github.com/internet-projects/mlx-tcq/blob/main/THIRD_PARTY_NOTICE).
- Formats, runtimes and the importance matrix: [MLX](https://github.com/ml-explore/mlx) (Apple) and [llama.cpp](https://github.com/ggml-org/llama.cpp) (ggml).

NetProjects is not affiliated with any of these projects.

LayerFit™ is a NetProjects trademark. Builds: [huggingface.co/netprojects](https://huggingface.co/netprojects)
· [netprojects.com](https://netprojects.com)
