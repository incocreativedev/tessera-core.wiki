Tessera exports 77 public symbols from `tessera/__init__.py`. This page lists all of them grouped by category.

```python
import tessera
print(len(tessera.__all__))  # 77
```

---

## Fingerprinting

| Export | Type | Description |
|--------|------|-------------|
| `ActivationFingerprint` | class | Full-model activation statistics |
| `LayerFingerprint` | class | Per-layer activation statistics |
| `compute_fingerprints` | function | Compute fingerprints for a model |

---

## Universal Hub Space

| Export | Type | Description |
|--------|------|-------------|
| `UniversalHubSpace` | class | Manages encoder/decoder pair for one architecture |
| `EncoderMLP` | class | Projects model activations → hub space (2048-dim) |
| `DecoderMLP` | class | Projects hub space → model activations |

---

## Tokens

| Export | Type | Description |
|--------|------|-------------|
| `TesseraToken` | dataclass | Self-describing token with metadata, UHS vector, and lineage |
| `KnowledgeType` | enum | Type of knowledge (ACTIVATION, WEIGHT, etc.) |
| `TokenSerializer` | class | Legacy SafeTensors + JSON serialisation |

---

## Transfer modes

| Export | Type | Description |
|--------|------|-------------|
| `ModeATransfer` | class | Core activation transfer (7-step pipeline) |
| `ModeAQTransfer` | class | Quantisation-aware activation transfer |
| `ModeWTransfer` | class | Weight-level transfer |
| `ModeBTransfer` | class | Stub (planned) |
| `ModeCTransfer` | class | Stub (planned) |
| `ModeDTransfer` | class | Stub (planned) |
| `SWAPProjection` | class | Bidirectional transfer |

---

## Quantisation (Mode AQ)

| Export | Type | Description |
|--------|------|-------------|
| `QuantConfig` | dataclass | Quantisation parameters (target, symmetric, per_channel) |
| `QuantTarget` | enum | INT8, INT4, FP16 |
| `FakeQuantize` | autograd.Function | STE-based fake quantisation |
| `QuantDecoderMLP` | class | Quantisation-aware decoder |
| `ModeAQTransfer` | class | (listed above, extends ModeATransfer) |

---

## Swarm

| Export | Type | Description |
|--------|------|-------------|
| `SwarmAggregator` | class | Multi-token weighted aggregation |
| `AggregationStrategy` | enum | Aggregation method |
| `swarm_metadata` | function | Helper for attaching swarm round info |
| `validate_for_swarm` | function | Token validation with optional signature check |
| `aggregate_tokens` | function | Convenience function for aggregation |
| `score_token` | function | Compute token quality score |
| `compute_credits` | function | Compute credit allocation |

---

## Policy & governance

| Export | Type | Description |
|--------|------|-------------|
| `accept_token` | function | Check if a token meets acceptance criteria |
| `check_round_acceptance` | function | Validate all tokens in a round |
| `RoundPolicy` | dataclass | Configurable acceptance rules |
| `MIN_ACCEPTED_CONTRIBUTORS` | int | Minimum contributors for a valid round |
| `MAX_CONTRIBUTOR_WEIGHT_FRACTION` | float | Max weight any single contributor can have |

---

## Credits & utility

| Export | Type | Description |
|--------|------|-------------|
| `CreditEntry` | dataclass | Single credit record |
| `CreditsLedger` | class | Tracks accumulated credits per contributor |
| `UTILITY_WEIGHTS` | dict | Default weights for utility components |
| `compute_quality_score` | function | Quality component (drift, accuracy) |
| `compute_novelty_score` | function | Novelty component (diversity) |
| `compute_freshness_score` | function | Freshness component (recency) |
| `compute_reliability_score` | function | Reliability component (consistency) |
| `compute_utility` | function | Weighted combination of all components |

---

## Audit & compliance

| Export | Type | Description |
|--------|------|-------------|
| `AuditEntry` | dataclass | Single audit log entry |
| `AuditLog` | class | Immutable event log |
| `AuditEventType` | enum | Event type classification |
| `generate_ai_bom` | function | AI Bill of Materials |
| `export_compliance_package` | function | Full regulatory export |
| `MAX_COMPOSED_EPSILON` | float | Global privacy budget cap (ε) |
| `MAX_COMPOSED_DELTA` | float | Global privacy budget cap (δ) |
| `DEFAULT_RETENTION_DAYS` | int | Default audit log retention |

---

## Correspondence & weight ops

| Export | Type | Description |
|--------|------|-------------|
| `LayerCorrespondence` | class | Cross-model layer alignment |
| `linear_cka` | function | Centered Kernel Alignment metric |
| `WeightSnapshot` | class | Frozen weight state |
| `WeightStats` | class | Per-layer weight statistics |
| `extract_weights` | function | Extract weight snapshot from model |
| `svd_compress` | function | SVD-based weight compression |
| `compute_weight_stats` | function | Compute weight statistics |

---

## Measurement

| Export | Type | Description |
|--------|------|-------------|
| `DriftMeasure` | class | KL-divergence activation drift |
| `WeightDriftMeasure` | class | Weight-space fidelity metric |

---

## Privacy

| Export | Type | Description |
|--------|------|-------------|
| `DifferentialPrivacy` | class | Gaussian (ε, δ)-DP mechanism |

---

## Projections

| Export | Type | Description |
|--------|------|-------------|
| `ProjectionType` | enum | Orthogonal, Conditional, Scaling, Reshape |
| `ProjectionHint` | class | Projection configuration hints |

---

## Binary format

| Export | Type | Description |
|--------|------|-------------|
| `TBFSerializer` | class | TBF v1.1 read/write |
| `QuantType` | enum | FLOAT32, FLOAT16, BFLOAT16, INT8 |

---

## Registry

| Export | Type | Description |
|--------|------|-------------|
| `AnchorRegistry` | class | Local file-based model registry |

---

## Signing & authentication

| Export | Type | Description |
|--------|------|-------------|
| `generate_keypair` | function | Generate Ed25519 key pair |
| `sign_token` | function | Sign a token (modifies in-place) |
| `verify_token_signature` | function | Verify signature validity |
| `is_signed` | function | Check if token has a signature |
| `strip_signature` | function | Remove signature fields |
| `private_key_to_pem` | function | Serialise private key to PEM bytes |
| `private_key_from_pem` | function | Deserialise private key from PEM bytes |
| `public_key_to_hex` | function | Public key → hex string |
| `public_key_from_hex` | function | Hex string → public key |
| `save_private_key` | function | Save private key to file |
| `load_private_key` | function | Load private key from file |
| `SIGNATURE_KEY` | str | Metadata key for signature hex |
| `PUBLIC_KEY_HEX_KEY` | str | Metadata key for public key hex |

---

## Next steps

- [[Architecture Map]] — visual module dependency graph
- [[Getting Started]] — quick start guide
