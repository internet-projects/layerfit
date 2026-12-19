# LayerFit versions

- **Next (in testing):** very small builds, around 2 bits and below, with trellis and ternary formats.

- **v3, December 2026 (current):** GPTQ error-feedback rounding; GGUF builds, with the model's own
  answers in the calibration text, scale refit, a second pass and a per-tensor check. First model: Muse
  Glimmer 1.5 30B.
- **v2:** fitted rounding ranges, held-out checks, transfer of recipes to fine-tunes of the same base.
- **v1:** bits per layer group chosen by measured sensitivity, compared with a standard build of the
  same size.
