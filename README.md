# LayerFit™

LayerFit is the NetProjects method for making large models small enough to run on your own computer
while keeping them close to the original. It is a work in progress that improves with each version.
**The current version is v3 (December 2026).** See [CHANGELOG.md](CHANGELOG.md) for earlier versions and
[RESULTS.md](RESULTS.md) for measured results.

LayerFit builds come in two formats: MLX for Macs with Apple Silicon, and GGUF for llama.cpp.
They load in standard tools (mlx-lm, mlx-vlm, LM Studio, llama.cpp) with no extra software.

Most LayerFit builds so far are MLX, and new ones are added all the time:
[all LayerFit builds](https://huggingface.co/models?author=netprojects&search=LayerFit). In every same-size comparison in
[RESULTS.md](RESULTS.md), LayerFit stayed closer to the original than the standard build.

This repository documents the method. Our scripts and tuned settings are not public.

## The goal

At the same file size, stay closer to the original model. Every LayerFit build is scored against the
original. A GGUF file carries the LayerFit name only if it scores clearly better than our standard file
of the same size (at least 10% lower KL divergence on documents). Otherwise it is published under a
standard name.

## What we measure

- **KL divergence** from the original model's predictions. Lower is better. This is the main score.
- **Same next token**: how often the build picks the same next token as the original.
- Both on ordinary documents and on the model's own answers to chat prompts, which is closer to
  real use. All test text is kept separate from the text used to build the file.
- Before every upload: smoke tests for text, code, tool calls, and images on vision models.

## How LayerFit v3 works

1. **Start from the original weights.** Every build starts from the publisher's BF16 release, pinned
   to an exact revision.
2. **Calibrate on sample text.** General text and code guide the quantization. For GGUF, the model's own
   answers to chat prompts are added, so it matches real use.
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
7. **Compare with the original** before publishing, as described above.

## What comes next

LayerFit keeps growing. We are testing very small builds, around 2 bits per weight and below, with
trellis and ternary formats. Methods that pass our same-size checks will join the recipe in a future
version, and the [changelog](CHANGELOG.md) will say what each version adds.

## Credits

- GPTQ: Elias Frantar, Saleh Ashkboos, Torsten Hoefler, Dan Alistarh, "GPTQ: Accurate Post-Training
  Quantization for Generative Pre-trained Transformers", ICLR 2023.
- GGUF per-tensor layouts: Unsloth's dynamic quants. Not affiliated with Unsloth.
- Formats and runtimes: MLX (Apple) and llama.cpp (ggml).

LayerFit™ is a NetProjects trademark. Builds: [huggingface.co/netprojects](https://huggingface.co/netprojects)
· [netprojects.com](https://netprojects.com)
