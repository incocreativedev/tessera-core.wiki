Mode A is the core transfer mode. It orchestrates the full 7-step pipeline: fingerprint, train UHS, encode, decode, fine-tune, measure drift, and package a token.

---

## Basic usage

```python
from tessera import ModeATransfer

transfer = ModeATransfer(
    transmitter=trained_model,       # nn.Module, trained on your task
    receiver=untrained_model,        # nn.Module, any architecture
    transmitter_id="teacher_v1",     # string identifier
    receiver_id="student_v1",        # string identifier
    device="cpu",                    # or "cuda"
    hub_dim=2048,                    # UHS dimension (default 2048)
)

token = transfer.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
    privacy_epsilon=1.0,             # differential privacy budget
)
```

---

## Constructor parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `transmitter` | `nn.Module` | required | The trained source model |
| `receiver` | `nn.Module` | required | The target model (any architecture) |
| `transmitter_id` | `str` | required | Identifier for the transmitter |
| `receiver_id` | `str` | required | Identifier for the receiver |
| `device` | `str` | `"cpu"` | Compute device |
| `hub_dim` | `int` | `2048` | Universal Hub Space dimension |

---

## Execute parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `train_dataloader` | `DataLoader` | required | Training data for UHS and fine-tuning |
| `val_dataloader` | `DataLoader` | required | Validation data for drift measurement |
| `privacy_epsilon` | `float` | `1.0` | Differential privacy epsilon budget |

---

## What execute() returns

A `TesseraToken` containing:

- `contributor_id` — the transmitter identifier
- `knowledge_type` — `KnowledgeType.ACTIVATION`
- `uhs_vector` — the 2048-dim hub space representation (torch.Tensor)
- `local_data_fingerprint` — SHA-256 hash of the training data characteristics
- `drift_score` — KL-divergence fidelity metric
- `privacy_epsilon` / `privacy_delta` — consumed privacy budget
- `timestamp` — ISO 8601 creation time
- `custom_metadata` — extensible dict for signatures, notes, etc.

---

## Internal pipeline steps

`execute()` runs these steps in order:

1. **`_collect_activations()`** — registers forward hooks on both models, runs the training data through, collects middle-layer activations
2. **`_pool_activations()`** — pools collected activations to a single representative tensor per model
3. **`_compatibility_score()`** — cosine similarity of pooled activation means (early diagnostic)
4. **Train TX UHS** — `UniversalHubSpace(d_model=tx_dim).train(tx_activations)`
5. **Train RX UHS** — `UniversalHubSpace(d_model=rx_dim).train(rx_activations)`
6. **Encode → Decode** — `tx_uhs.encode(tx_activations)` → `rx_uhs.decode(hub_vectors)`
7. **`_finetune_receiver()`** — MSE alignment of receiver activations to decoded targets
8. **`DriftMeasure.compute()`** — KL-divergence between TX and RX activation distributions
9. **Package** — construct `TesseraToken` with all metadata

---

## Tuning

**UHS training:** If round-trip error is high (>0.5), increase UHS training epochs. The default is usually sufficient for models under 512 dimensions. For wider models, also increase `hub_dim`.

**Fine-tuning:** The fine-tune step uses a small learning rate by default to avoid catastrophic forgetting. If the receiver already has useful features (e.g., from pre-training), consider reducing `finetune_epochs` or `finetune_lr`.

**Privacy:** Lower `privacy_epsilon` means stronger privacy guarantees but noisier activations. For production swarm use, 1.0 is a reasonable starting point. For internal-only transfers where privacy isn't a concern, use a higher value.

---

## Next steps

- [[Mode AQ — Quantisation-Aware Transfer]] — for edge/INT8 deployment
- [[SWAP — Bidirectional Transfer]] — two-way knowledge exchange
- [[Token Formats]] — saving and loading the output token
