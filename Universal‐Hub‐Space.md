# Universal Hub Space

The Universal Hub Space (UHS) is the core abstraction that makes Tessera architecture-agnostic. It's a shared 2048-dimensional latent space that any model can project into and out of.

---

## Architecture

Each model gets a paired **encoder** and **decoder**:

```
Model activations (d_model dim)
    │
    ▼
EncoderMLP: Linear(d_model, hidden) → LayerNorm → GELU → Linear(hidden, 2048) → L2-normalise
    │
    ▼
Hub vector (2048-dim, unit norm)
    │
    ▼
DecoderMLP: Linear(2048, hidden) → LayerNorm → GELU → Linear(hidden, d_model)
    │
    ▼
Reconstructed activations (d_model dim)
```

The encoder always L2-normalises its output, placing all hub vectors on the unit hypersphere. The decoder does **not** normalise — it reconstructs raw activation magnitudes.

The hidden dimension defaults to `max(d_model, hub_dim)`, giving the MLP enough capacity to learn a faithful projection in both directions.

---

## Training

UHS training uses two losses jointly:

**InfoNCE (contrastive):** Pulls activations from the same data point close together in hub space, pushes activations from different data points apart. This preserves the relational structure of the model's representations.

**Reconstruction:** Minimises MSE between original activations and round-tripped activations (encode → decode). This preserves magnitude and fine-grained information.

```python
from tessera import UniversalHubSpace

uhs = UniversalHubSpace(d_model=256, hub_dim=2048)
uhs.train(activations, epochs=10, lr=1e-3, batch_size=64)

# Check fidelity
error = uhs.round_trip_error(test_activations)
print(f"Round-trip error: {error:.4f}")  # want < 0.3
```

---

## Choosing hub_dim

The default of 2048 works well for models with `d_model` up to ~512. For wider models, increase the hub dimension proportionally.

| Model d_model | Recommended hub_dim | Rationale |
|---------------|--------------------:|-----------|
| ≤ 512 | 2048 (default) | Hub is 4× larger than model width |
| 512 – 2048 | 4096 | Prevents information bottleneck |
| > 2048 | 8192 | Wide models need proportionally wider hub |

**How to tell if it's too small:** If `round_trip_error()` exceeds 0.5, the hub can't faithfully represent the model's activation space. Increase `hub_dim` and retrain.

---

## Using a pre-trained UHS

Once you've trained encoder/decoder pairs for a given architecture, you can reuse them. The `AnchorRegistry` stores trained UHS pairs locally.

```python
from tessera import AnchorRegistry

registry = AnchorRegistry("./anchors")

# Save after training
registry.register("transformer_128d", uhs)

# Load for future transfers
uhs = registry.load("transformer_128d")
```

This avoids retraining the UHS every time you do a transfer with the same architecture.

---

## Key properties

- **Unit hypersphere:** All hub vectors have L2 norm = 1. This makes cosine similarity meaningful and prevents magnitude-based shortcuts.
- **O(1) per architecture:** One encoder + one decoder. No pairwise training required.
- **Deterministic given seed:** Same data + same seed = same UHS. Reproducible transfers.
- **Architecture-agnostic:** The hub doesn't know or care what generated the activations. Transformers, CNNs, LSTMs, MLPs — all project into the same space.

---

## Next steps

- [[How It Works]] — where UHS fits in the 7-step pipeline
- [[Mode AQ — Quantisation-Aware Transfer]] — quantisation-aware decoder variant
- [[Architecture Map]] — module dependency graph
