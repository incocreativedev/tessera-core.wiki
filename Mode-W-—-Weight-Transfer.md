Mode W transfers knowledge at the weight level rather than the activation level. Instead of encoding how a model behaves (activations), it encodes what a model stores (weight statistics and structure).

-

## When to use Mode W

Mode W is useful when you want to transfer structural knowledge — weight distributions, sparsity patterns, or low-rank approximations — rather than behavioural knowledge. It's complementary to Mode A, not a replacement.

Use Mode W when:
- You want to initialise a receiver's weights closer to a good solution before fine-tuning
- The transmitter and receiver share similar layer structures
- You're combining with Mode A for a two-phase transfer (weights first, then activations)

Use Mode A instead when:
- The architectures are very different (e.g., Transformer → CNN)
- You care about behavioural fidelity, not weight similarity

---

## Basic usage

```python
from tessera import ModeWTransfer

transfer = ModeWTransfer(
    transmitter=trained_model,
    receiver=untrained_model,
    transmitter_id="source_v1",
    receiver_id="target_v1",
)

token = transfer.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
)
```

---

## Related tools

Mode W works well with the weight operations module:

```python
from tessera import extract_weights, svd_compress, compute_weight_stats

# Extract weight snapshots
snapshot = extract_weights(model)

# Compute statistics
stats = compute_weight_stats(snapshot)

# SVD compression for efficient transfer
compressed = svd_compress(snapshot, rank=64)
```

---

## Next steps

- [[Mode A — Activation Transfer]] — behavioural transfer (the core pipeline)
- [[SWAP — Bidirectional Transfer]] — two-way exchange
