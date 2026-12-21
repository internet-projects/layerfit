# LayerFit versions

- **Next (in testing):** TCQ for more models, and sizes below 2 bits.

- **v3.1, December 2026 (current):** LayerFit TCQ, a trellis format for 2 to 4 bits with its own MLX
  decoder, also for mixture-of-experts models; text-only builds with a vision add-on; broader sample text for MLX; scale tuning after rounding. First models: Muse Glimmer 1.5 30B
  and Nemotron Labs Cascade 3 30B A3B.

- **v3, December 2026:** GPTQ error-feedback rounding; GGUF builds, with the model's own
  answers in the calibration text, scale refit, a second pass and a per-tensor check. First model: Muse
  Glimmer 1.5 30B.
- **v2:** fitted rounding ranges, held-out checks, transfer of recipes to fine-tunes of the same base.
- **v1:** bits per layer group chosen by measured sensitivity, compared with a standard build of the
  same size.
