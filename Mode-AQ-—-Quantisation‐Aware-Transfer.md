# Mode AQ — Quantisation-Aware Transfer

Mode AQ extends Mode A with quantisation-aware training for edge deployment. It ensures the knowledge transfer survives INT8/INT4/FP16 quantisation by training the decoder to produce outputs that are already compatible with the target quantisation grid.

---

## Why this exists

Standard Mode A transfers work beautifully at full precision. But when you deploy the receiver to edge hardware (ARM Cortex-A, Qualcomm Hexagon, Edge TPU), the model gets quantised — and that quantisation can destroy the fine-grained activation patterns that Tessera transferred.

Mode AQ solves this by making the decoder **quantisation-aware** during transfer. It uses fake quantisation with a straight-through estimator (STE) so gradients flow through the quantisation operation during training, but the output values snap to the target precision grid.

---

## Basic usage

```python
from tessera import ModeAQTransfer, QuantConfig, QuantTarget

# Configure for INT8 deployment
config = QuantConfig(
    target=QuantTarget.INT8,
    symmetric=True,
    per_channel=False,
)

transfer = ModeAQTransfer(
    transmitter=cloud_model,
    receiver=edge_model,
    transmitter_id="cloud_v2",
    receiver_id="edge_arm_v1",
    quant_config=config,
)

token = transfer.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
    privacy_epsilon=1.0,
)

# Check quantisation fidelity
fidelity = token.custom_metadata.get("quant_fidelity", {})
print(f"SQNR: {fidelity['sqnr_db']:.1f} dB")
print(f"Relative error: {fidelity['relative_error']:.4f}")
print(f"Clipping fraction: {fidelity['clipping_fraction']:.4f}")
```

---

## QuantTarget options

| Target | Bits | q_min | q_max | Typical use case |
|--------|------|-------|-------|-----------------|
| `QuantTarget.INT8` | 8 | -128 | 127 | ARM Cortex-A (NEON), most edge hardware |
| `QuantTarget.INT4` | 4 | -8 | 7 | Extreme compression, MCUs |
| `QuantTarget.FP16` | 16 | — | — | NVIDIA Jetson, GPU inference |

---

## QuantConfig

```python
from tessera import QuantConfig, QuantTarget

config = QuantConfig(
    target=QuantTarget.INT8,    # quantisation target
    symmetric=True,             # symmetric quantisation (zero_point = 0)
    per_channel=False,          # per-tensor (False) or per-channel (True)
    calibration_batches=4,      # batches used to calibrate scale/zero_point
)
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `target` | `QuantTarget` | required | Target precision |
| `symmetric` | `bool` | `True` | Symmetric quantisation (recommended for most hardware) |
| `per_channel` | `bool` | `False` | Per-channel vs per-tensor quantisation |
| `calibration_batches` | `int` | `4` | Number of batches for scale calibration |

`q_min` and `q_max` are auto-computed from `target` and `symmetric`.

---

## How it works

ModeAQTransfer inherits steps 1–3 from ModeATransfer (fingerprint, compatibility, train TX UHS) and overrides steps 4–7:

**Step 4 (modified) — Train quantisation-aware RX UHS:** Replaces the standard `DecoderMLP` with `QuantDecoderMLP`, which applies fake quantisation to its output during training. The straight-through estimator allows gradients to flow through the quantise→dequantise operation.

**Step 5 (modified) — Encode → quantised decode:** Hub vectors are decoded through the `QuantDecoderMLP`, producing outputs that are already snapped to the quantisation grid.

**Step 6 (modified) — Quantisation-aware fine-tuning:** The receiver is fine-tuned against quantised targets, so it learns to align its activations with values that survive quantisation.

**Step 7 (modified) — Measure quantisation fidelity:** In addition to standard drift measurement, computes SQNR (signal-to-quantisation-noise ratio), relative error, and clipping fraction. These are stored in `token.custom_metadata["quant_fidelity"]`.

---

## Fake quantisation and STE

The core mechanism is fake quantisation — a differentiable approximation of the quantise→dequantise round-trip:

```
Forward:  x → clamp(round(x/scale) + zero_point, q_min, q_max) → (result - zero_point) * scale
Backward: straight-through (gradient passes through unchanged within clamp range)
```

This is implemented as `FakeQuantize`, a custom `torch.autograd.Function`. During training, the decoder learns to produce outputs that are minimally affected by the quantisation grid. At deployment time, the receiver's activations are already aligned with quantised values.

---

## Fidelity metrics

Mode AQ adds three quantisation-specific metrics to the token:

| Metric | Good | Acceptable | Poor |
|--------|------|------------|------|
| SQNR (dB) | > 20 | > 10 | < 10 |
| Relative error | < 0.01 | < 0.05 | > 0.05 |
| Clipping fraction | < 0.01 | < 0.05 | > 0.05 |

**SQNR** (signal-to-quantisation-noise ratio) is the primary metric. It measures how much of the original signal survives quantisation. 20+ dB is excellent for INT8; expect lower values for INT4.

**Relative error** is the mean absolute difference between full-precision and quantised outputs, normalised by the signal magnitude.

**Clipping fraction** is the proportion of values that hit the quantisation grid boundaries (q_min or q_max). High clipping means the scale factor is wrong or the dynamic range is too large for the target precision.

---

## Target hardware notes

| Hardware | Recommended config | Notes |
|----------|--------------------|-------|
| ARM Cortex-A (NEON) | INT8, symmetric, per-tensor | Most common edge target |
| Qualcomm Hexagon DSP | INT8, symmetric, per-channel | Per-channel often better on Hexagon |
| Edge TPU (Coral) | INT8, symmetric, per-tensor | Requires symmetric quantisation |
| NVIDIA Jetson | FP16 | GPU inference, no integer quantisation needed |
| RISC-V Vector | INT8, symmetric, per-tensor | Emerging, similar constraints to ARM |

---

## Next steps

- [[Mode A — Activation Transfer]] — the full-precision parent pipeline
- [[Token Formats]] — saving quantisation-aware tokens
- [[Cross-Architecture Benchmarks]] — validation results
