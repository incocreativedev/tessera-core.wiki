Tessera includes a Gaussian differential privacy mechanism that adds calibrated noise to activations before they leave the transmitter. This provides formal privacy guarantees — even if an adversary sees the token, they can't reliably infer individual training examples.

---

## Basic usage

Privacy is built into the transfer pipeline. Just set `privacy_epsilon`:

```python
transfer = ModeATransfer(
    transmitter=model, receiver=target,
    transmitter_id="tx", receiver_id="rx",
)

token = transfer.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
    privacy_epsilon=1.0,  # ε budget
)

print(f"Privacy: ε={token.privacy_epsilon}, δ={token.privacy_delta}")
```

---

## The (ε, δ) framework

Tessera uses (ε, δ)-differential privacy:

- **ε (epsilon)** — the privacy budget. Lower = stronger privacy, more noise. A value of 1.0 is a reasonable default for production swarm use.
- **δ (delta)** — the failure probability. Typically set to 1/N² where N is the dataset size.

The Gaussian mechanism adds noise from N(0, σ²) where σ is calibrated to achieve the target (ε, δ).

---

## Using DifferentialPrivacy directly

```python
from tessera import DifferentialPrivacy

dp = DifferentialPrivacy(epsilon=1.0, delta=1e-5)

# Add noise to activations
noisy_activations = dp.add_noise(activations)
```

---

## Choosing epsilon

| Epsilon | Privacy level | Use case |
|---------|---------------|----------|
| 0.1 – 0.5 | Strong | Sensitive medical/financial data |
| 1.0 | Moderate | Standard production swarm |
| 5.0 – 10.0 | Weak | Internal-only transfers, low risk |
| > 10 | Minimal | Effectively no privacy (for testing) |

Lower epsilon means more noise, which can reduce transfer fidelity. There's a fundamental trade-off between privacy and utility.

---

## Compliance limits

The audit module enforces global privacy budget caps:

```python
from tessera import MAX_COMPOSED_EPSILON, MAX_COMPOSED_DELTA

print(f"Max composed ε: {MAX_COMPOSED_EPSILON}")
print(f"Max composed δ: {MAX_COMPOSED_DELTA}")
```

If a contributor's cumulative privacy spend across multiple rounds exceeds these limits, the compliance package will flag it.

---

## Next steps

- [[Token Signing]] — authentication on top of privacy
- [[Audit Trail]] — tracking privacy budget consumption
- [[Mode A — Activation Transfer]] — where privacy is applied
