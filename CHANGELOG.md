# LayerFit versions

One entry per version, newest first. Each entry says what is new, what it builds on and where it was first used.
A new version adds to the earlier ones; builds already online stay valid. Measured results are in
[RESULTS.md](RESULTS.md), and full sources are in the [credits](README.md#credits). This page went online with v3;
v1 and v2 are described from our build notes.

## Since v4.4 (30 and 31 December 2026)

**New builds and a package to run them. The recipe is still v4.4.**

- **[mlx-tcq](https://github.com/internet-projects/mlx-tcq).** Our open source package runs LayerFit TCQ builds on Macs with one install and one command.
  Version 0.1 came out on 30 December. Version 0.2, on 31 December, added drafters for faster text and models in EXL3 and more of Sushi's STQ packs.
  Version 0.2.1, the same day, keeps the n-gram table of more Qwen4 builds on disk, which saves about 12 GB of memory with a 4-bit table.
- **TCQ above 4 bits.** Muse Glimmer 1.5 30B TCQ 4.5-bit, with the larger code table and a 5-bit output head.
- **More models in TCQ.** Gemma 4 26B-A4B at 2.5, 3, 3.5 and 4 bits, and Qwen3.8 27B at 2.5, 3 and 4 bits.
- **Scale tuning in larger GGUF files.** Cascade 3 LayerFit-IQ4_NL and LayerFit-Q4_K_XL now have tuned scales, at the same size. KL on documents
  fell by 14% and 3%.
- **Docs.** The README has a section on [GPTQ in LayerFit](README.md#gptq-in-layerfit) and one on
  [mlx-tcq](README.md#mlx-tcq-one-command-for-tcq-builds).

## v4.4, 29 December 2026 (current)

**The sample text now starts the way the model expects, and new ideas face a harder test before they go in.**

- **Start token in the sample text.** Many models always read a special start token first. We now check this for every
  model, and if it does, every piece of sample text for rounding and tuning begins with it.
- **Tuning speed chosen per size.** TCQ builds are tuned at more than one speed, and the untuned file stays a
  candidate, so tuning can no longer make a good file worse.
- **What it brings.** Together with a little extra weight on the first token, these changes lowered the KL of Gemma 4 31B TCQ 2.5-bit by 11.5% at the same size, on QuantMark's 210
  test rows. In a short test on Muse Glimmer the start token made no difference.
- **Harder tests for new ideas.** An idea is judged on kinds of text that are not in the sample text, and a gain under 5% needs a repeat
  run. One idea that looked good on a few layers, a correction for the rounding errors of earlier layers, showed no
  gain in larger tests, so it is not used.
- **Builds on:** GPTQ, DWQ in Apple's mlx-lm (scale tuning), and earlier reports of the start-token problem
  in GPTQ: GPTQModel issues 4393 and 4459, and the study
  [The First Token Matters](https://github.com/mahathirmoon/sink-in-the-hessian).
- **First builds:** Gemma 4 31B, LayerFit TCQ 2.5-bit, 3-bit and 4-bit.

## v4.3, 27 December 2026

**Scale tuning now reaches the experts too. In the smallest mixture-of-experts files it gives the biggest gain from tuning so far.**

- **The experts are tuned too.** v4.2 tuned the block scales of the parts every token passes through. The smallest files
  round the experts hardest, so the experts' scales are now tuned in the same run, against the original model's predictions. The rounded codes, the format and the file size stay the same, and the file still runs in standard llama.cpp.
- **What it brings.** KL on documents fell by 31% for the 9.7 GB file, 19% for the 13.8 GB file and 14% for the 16.0 GB file, at the same size.
- **Builds on:** DWQ in Apple's mlx-lm (scale tuning) and FITQ 2.0 (part of the sample text, and ideas for the tuning
  schedule).
- **First builds:** Nemotron Labs Cascade 3 30B A3B, LayerFit-Q2_0, LayerFit-Q2_0_M and LayerFit-Q2_0_L.

## v4.2, 26 December 2026

**Small GGUF files of mixture-of-experts models get closer to the original at the same size.**

- **Scale tuning for mixture-of-experts GGUF files.** After quantization, the block scales of the parts every token
  passes through are tuned against the original model's predictions. The rounded codes, the format and the file size
  stay the same, so the file still runs in standard llama.cpp.
- **The gain carries over to fine-tunes.** Where an adapter changes only some of the weights, the build takes the tuned
  weights of the base model and quantizes only the changed ones again.
- **One best file per type.** When a better file replaces one of the same type, the older one moves to the
  `older-files` branch of its repo.
- **TCQ on macOS 27.** A fix for Metal 4.1 is in the decoder of every TCQ repo. MLX fixed the same problem first
  ([mlx#4594](https://github.com/ml-explore/mlx/pull/4594)); thanks to [barnabycarter](https://huggingface.co/barnabycarter), who brought the fix to our decoder.
- **Builds on:** DWQ in Apple's mlx-lm (scale tuning) and FITQ 2.0 (part of the sample text, and ideas for the tuning
  schedule).
- **First builds:** Qwen4 35B A3B, LayerFit-Q3_K_XL (25 December) and LayerFit-Q2_K_XL (26 December), and the same two
  files with the Hermes, pi, OpenCode and omp adapters.

## v4.1, 23 December 2026

**TCQ at 3 bits becomes standard, and looped models are supported.**

- **TCQ at 3 bits too.** Every 3-bit build is also made as TCQ, and the TCQ build is published when it stays closer to
  the original. The normal 3-bit stays online for apps without the decoder.
- **Loop-aware fitting.** In looped models, the shared layers are fitted on every pass through the loop.
- **Builds on:** QTIP and Sushi (trellis), GPTQ (rounding).
- **First model:** Nemotron Labs Dory 2.0 4B.

## v4, 23 December 2026

**Stricter comparisons, and better calibration for GGUF and for mixture-of-experts models.**

- **Paired comparison.** Two builds of the same size are compared on the same passages, with a confidence interval, so
  a difference that could be chance does not count as a gain.
- **Expert coverage.** A check that the sample text reaches every expert of a mixture-of-experts model.
- **Broader sample text for GGUF.** General text, code, several languages and the model's own answers, as in MLX since
  v3.1.
- **Builds on:** FITQ (the ideas behind the coverage check and the paired comparison; the code is ours).
- **First builds:** Muse Glimmer 1.5 30B, LayerFit-Q5_K_M (23 December), then LayerFit-IQ4_XS and new versions of
  LayerFit-IQ2_XXS and LayerFit-IQ3_XXS (24 December).

## v3.2, 22 December 2026

**Scale tuning comes to GGUF.**

- **Scale tuning for very small GGUF files.** An optional last step for the smallest sizes. Until then it was used
  only in MLX.
- **The 5% rule is a guide.** A build that is better on both kinds of test text and passes every check can carry the LayerFit
  name with a gain slightly under 5%.
- **Builds on:** DWQ in Apple's mlx-lm.
- **First build:** Muse Glimmer 1.5 30B, LayerFit-IQ2_XXS.

## v3.1, 21 December 2026

**LayerFit TCQ: smaller builds that stay closer to the original.**

- **LayerFit TCQ.** A trellis format with our own decoder for plain MLX, also for mixture-of-experts models.
- **Text-only builds with a vision add-on.** Less memory on small Macs, with images still possible in MLX-VLM.
- **Broader sample text for MLX.** General text, code, several languages and the model's own answers.
- **Scale tuning after rounding,** for low-bit MLX and TCQ.
- **Builds on:** QTIP (the trellis idea), Sushi (format and rounding tool), DWQ in Apple's mlx-lm (scale tuning).
- **First models:** Muse Glimmer 1.5 30B and Nemotron Labs Cascade 3 30B A3B (including a 1.75-bit build), then
  Gemma 4 31B.

## v3, 19 December 2026

**Error-feedback rounding, and the first LayerFit GGUF files.**

- **GPTQ rounding.** Each rounding error is passed on to the weights not yet rounded, so errors cancel instead of
  adding up. Written directly in the MLX and GGUF formats.
- **LayerFit for GGUF.** Scale refit, a second rounding pass, and a check that keeps the best version of each tensor.
- **The model's own answers** become part of the GGUF sample text, which is closer to real use.
- **Builds on:** GPTQ, llama.cpp's importance matrix, and Unsloth's dynamic layouts as the starting layout.
- **First models:** Muse Glimmer 1.5 30B, then Nemotron Labs Cascade 3 30B A3B (GGUF).

## v2, 26 November 2026

**Fitted rounding, and one recipe for a whole family of models.**

- **Fitted rounding ranges.** The range of each group is chosen by the error that matters, not by the largest weight.
- **Held-out checks.** Test text is kept apart from the text used to make the build.
- **Transfer to fine-tunes.** A recipe found on a base model is reused for fine-tunes of that model and checked again.
- **Builds on:** the importance-matrix idea from llama.cpp, in MLX format.
- **First builds:** Qwen3.8-27B (26 November), then its super-adapter, pi, Hermes and OpenCode versions (27 November).

## v1, 22 November 2026

**The first LayerFit builds, for MLX.**

- **Bits where they matter.** Bits per layer group are chosen by measured sensitivity, instead of the same number
  everywhere.
- **Fair comparison.** Every build is compared with a standard build of the same size.
- **First model:** Inkling 2 Mini, online under the LayerFit name since 26 November.

## Next (in testing)

TCQ builds for more models, and better small builds of mixture-of-experts models.
