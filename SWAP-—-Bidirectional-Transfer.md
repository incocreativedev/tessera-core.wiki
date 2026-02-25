SWAP enables two models to exchange knowledge simultaneously. Instead of a one-way teacher→student transfer, both models learn from each other.

---

## Basic usage

```python
from tessera import SWAPProjection

swap = SWAPProjection(
    model_a=model_one,
    model_b=model_two,
    model_a_id="specialist_nlp",
    model_b_id="specialist_vision",
)

token = swap.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
)
```

---

## How it differs from Mode A

In Mode A, the transmitter is frozen — it teaches but doesn't learn. SWAP runs the pipeline in both directions: A→B and B→A. Both models are updated.

This is particularly useful when two models have complementary strengths — for example, one is good at one subset of tasks and the other at a different subset. After SWAP, both benefit from each other's specialisation.

---

## Projection types

SWAP uses the projection gates system (`gates.py`) to manage how knowledge flows between models:

| ProjectionType | Behaviour |
|----------------|-----------|
| `Orthogonal` | Fan-out projection, preserves distances |
| `Conditional` | Gated projection based on input characteristics |
| `Scaling` | Magnitude-adjusted projection |
| `Reshape` | Low-rank SVD reshape for dimension mismatch |

---

## Next steps

- [[Mode A — Activation Transfer]] — one-way transfer
- [[Swarm Rounds]] — multi-contributor aggregation
