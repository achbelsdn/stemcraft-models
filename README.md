# StemCraft Models

Optional ONNX stem-separation models for [StemCraft](https://github.com/achbelsdn) — an offline music trainer (stems separation, drum detail, text-conditioned solo extraction). All models run locally via ONNX Runtime, CPU only.

Releases: <https://github.com/achbelsdn/stemcraft-models/releases>

## Models

| File | Size | Tracks | Source | License |
|---|---|---|---|---|
| `drumsep_v2_w10_f16w.onnx` | ~168 Mo | kick, snare, cymbals, toms | [Acapellas/drumsep-v2-onnx](https://huggingface.co/Acapellas/drumsep-v2-onnx) (inagoy/drumsep fine-tune) | MIT |
| `clapsep_fp16.onnx` | ~237 Mo | brass, strings, synths | [CLAPSep](https://github.com/Aisaka0v0/CLAPSep) — custom single-graph ONNX export (decoder + HTS-AT + LoRA merged, FP16) | MIT |

`htdemucs_6s` (6 stems: vocals/drums/bass/guitar/piano/other) is bundled in the app installer and not hosted here.

## Integrity

The app verifies SHA-256 before installing:

- `drumsep_v2_w10_f16w.onnx` : `b05779ea756870f3fe359c63ac501dd12caf3b24d66237b1404bb4dd5b32839a`
- `clapsep_fp16.onnx` : `c340cfd9acb792d9a95c4470500975ee8bdcaf0f63208f070427dd1afb66d019`
