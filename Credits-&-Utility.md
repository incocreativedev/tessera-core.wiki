The credits system scores each token's contribution to a swarm round, enabling fair attribution and incentive alignment.

---

## Utility scoring

Each token's utility is computed as a weighted combination of four component scores:

```python
from tessera import compute_utility, UTILITY_WEIGHTS

score = compute_utility(token)
# Returns a float between 0.0 and 1.0
```

### Component scores

| Component | Function | What it measures |
|-----------|----------|------------------|
| Quality | `compute_quality_score(token)` | Transfer fidelity — low drift, high accuracy delta |
| Novelty | `compute_novelty_score(token)` | How different this token is from others in the round |
| Freshness | `compute_freshness_score(token)` | Recency of the contribution |
| Reliability | `compute_reliability_score(token)` | Consistency of the contributor's historical submissions |

### Default weights

```python
from tessera import UTILITY_WEIGHTS

print(UTILITY_WEIGHTS)
# {'quality': 0.4, 'novelty': 0.3, 'freshness': 0.15, 'reliability': 0.15}
```

Quality and novelty dominate because a swarm benefits most from high-fidelity, diverse contributions.

---

## Credits ledger

The `CreditsLedger` tracks accumulated credits per contributor across rounds:

```python
from tessera import CreditsLedger, CreditEntry

ledger = CreditsLedger()

# Record a credit
entry = CreditEntry(
    contributor_id="contributor_a",
    round_id="round_042",
    utility=0.85,
    credits=8.5,
)
ledger.record(entry)

# Query
total = ledger.balance("contributor_a")
history = ledger.history("contributor_a")
```

---

## Individual scoring

You can compute individual scores for diagnostic purposes:

```python
from tessera import (
    compute_quality_score,
    compute_novelty_score,
    compute_freshness_score,
    compute_reliability_score,
)

print(f"Quality:     {compute_quality_score(token):.3f}")
print(f"Novelty:     {compute_novelty_score(token):.3f}")
print(f"Freshness:   {compute_freshness_score(token):.3f}")
print(f"Reliability: {compute_reliability_score(token):.3f}")
```

---

## Next steps

- [[Swarm Rounds]] — where credits are earned
- [[Policy & Acceptance]] — rules for participation
- [[Audit Trail]] — recording credit allocations
