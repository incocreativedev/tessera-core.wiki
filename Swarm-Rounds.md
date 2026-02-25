Swarm rounds let multiple contributors submit tokens to a shared aggregation, combining knowledge from several trained models into one.

---

## Core concept

Instead of a single teacher→student transfer, a swarm round collects tokens from N contributors, validates them, scores their quality, and produces a weighted aggregate. The result is stronger than any single contributor because it combines diverse knowledge.

```
Contributor A → Token A ─┐
Contributor B → Token B ─┤→ SwarmAggregator → Aggregated Token
Contributor C → Token C ─┘
```

---

## Basic usage

```python
from tessera import SwarmAggregator, AggregationStrategy, validate_for_swarm

# Validate each token before aggregation
for token in submitted_tokens:
    validate_for_swarm(token, require_signature=True)

# Aggregate
aggregator = SwarmAggregator(strategy=AggregationStrategy.WEIGHTED_MEAN)
result = aggregator.aggregate(submitted_tokens)
```

---

## Aggregation strategies

| Strategy | Behaviour |
|----------|-----------|
| `WEIGHTED_MEAN` | Weight tokens by their quality score |
| More strategies planned | — |

---

## Validation

`validate_for_swarm()` checks that a token is well-formed and suitable for aggregation:

- Token has all required fields
- UHS vector has correct dimensionality
- Privacy budget is within acceptable bounds
- (Optional) Signature is present and valid

```python
from tessera import validate_for_swarm

# Basic validation
validate_for_swarm(token)

# With signature requirement
validate_for_swarm(token, require_signature=True)
```

---

## Scoring and weighting

Each token is scored before aggregation using the utility system:

```python
from tessera import score_token, compute_credits

score = score_token(token)
credits = compute_credits(token)
```

See [[Credits & Utility]] for the full scoring breakdown.

---

## Swarm metadata

Helper for attaching swarm round information to tokens:

```python
from tessera import swarm_metadata

metadata = swarm_metadata(
    round_id="round_042",
    contributor_count=5,
    strategy="weighted_mean",
)
```

---

## Next steps

- [[Policy & Acceptance]] — governance rules for who can participate
- [[Credits & Utility]] — how tokens are scored and credited
- [[Token Signing]] — authenticating contributors
