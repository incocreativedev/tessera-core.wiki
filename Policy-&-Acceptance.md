The policy module governs who can participate in swarm rounds and how contributions are validated.

---

## Token acceptance

```python
from tessera import accept_token

# Check if a single token meets acceptance criteria
accepted, reason = accept_token(token, policy=None)

if not accepted:
    print(f"Rejected: {reason}")
```

---

## Round-level acceptance

```python
from tessera import check_round_acceptance, RoundPolicy

policy = RoundPolicy(
    min_contributors=3,
    max_weight_fraction=0.4,
)

# Check all tokens in a round
accepted_tokens = check_round_acceptance(all_tokens, policy=policy)
```

---

## Built-in constants

| Constant | Default | Purpose |
|----------|---------|---------|
| `MIN_ACCEPTED_CONTRIBUTORS` | 3 | Minimum contributors for a valid round |
| `MAX_CONTRIBUTOR_WEIGHT_FRACTION` | 0.4 | No single contributor can dominate the aggregate |

These prevent Sybil attacks (one contributor submitting many tokens to dominate the round) and ensure diversity in the aggregated knowledge.

---

## RoundPolicy

The `RoundPolicy` dataclass lets you customise acceptance rules per round:

```python
from tessera import RoundPolicy

policy = RoundPolicy(
    min_contributors=5,        # require more diversity
    max_weight_fraction=0.25,  # stricter dominance limit
)
```

---

## Next steps

- [[Swarm Rounds]] — the aggregation pipeline
- [[Credits & Utility]] — scoring accepted contributions
- [[Audit Trail]] — logging acceptance decisions
