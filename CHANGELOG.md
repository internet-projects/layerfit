# LayerFit versions

- **Next (in testing):** TCQ for more models, and sizes below 2 bits.

- **v4.1, December 2026 (current):** TCQ at 3 bits too: every 3-bit build is also made as TCQ, and the TCQ
  build is published when it stays closer to the original; the normal 3-bit stays online. Loop-aware fitting for
  looped models, where shared layers are fitted on every pass. First model: Nemotron Labs Dory 2.0 4B.
- **v4, December 2026:** a paired statistical check for every same-size comparison, and a check that
  calibration reaches every expert in mixture-of-experts models.

- **v3.1, December 2026:** LayerFit TCQ, a trellis format for 2 to 4 bits with its own MLX
  decoder, also for mixture-of-experts models; text-only builds with a vision add-on; broader sample text for MLX; scale tuning after rounding. First models: Muse Glimmer 1.5 30B
  and Nemotron Labs Cascade 3 30B A3B.

- **v3, December 2026:** GPTQ error-feedback rounding; GGUF builds, with the model's own
  answers in the calibration text, scale refit, a second pass and a per-tensor check. First model: Muse
  Glimmer 1.5 30B.
- **v2:** fitted rounding ranges, held-out checks, transfer of recipes to fine-tunes of the same base.
- **v1:** bits per layer group chosen by measured sensitivity, compared with a standard build of the
  same size.
