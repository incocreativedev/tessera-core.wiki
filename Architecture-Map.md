This page shows how Tessera's modules relate to each other. Use it to understand the dependency graph and find the right entry point for what you're building.

---

## Module dependency graph

```
                          ┌─────────────┐
                          │   cli.py    │
                          │   api.py    │
                          │ mcp_server  │
                          └──────┬──────┘
                                 │ uses
                    ┌────────────┼────────────┐
                    ▼            ▼             ▼
             ┌────────────┐ ┌────────┐ ┌────────────┐
             │ transfer.py│ │swap.py │ │  swarm.py  │
             │ (Mode A)   │ │ (SWAP) │ │ aggregator │
             └─────┬──────┘ └───┬────┘ └──────┬─────┘
                   │            │              │
          ┌────────┤            │         ┌────┴─────┐
          ▼        ▼            │         ▼          ▼
   ┌──────────┐ ┌───────┐      │  ┌──────────┐ ┌─────────┐
   │mode_aq.py│ │uhs.py │◄─────┘  │policy.py │ │credits.py│
   │ (ModeAQ) │ │encoder │         └──────────┘ └─────────┘
   └──────────┘ │decoder │
                └───┬────┘
                    │
          ┌─────────┼──────────┐
          ▼         ▼          ▼
   ┌────────────┐ ┌──────┐ ┌──────────┐
   │fingerprint │ │drift │ │correspond│
   │   .py      │ │ .py  │ │  ence.py │
   └────────────┘ └──────┘ └──────────┘

   ┌──────────────────────────────────────────┐
   │           Cross-cutting modules          │
   ├──────────┬──────────┬──────────┬─────────┤
   │token.py  │signing.py│privacy.py│audit.py │
   │binary.py │          │          │         │
   ├──────────┼──────────┼──────────┼─────────┤
   │gates.py  │weight_ops│registry  │utils.py │
   └──────────┴──────────┴──────────┴─────────┘
```

---

## Module purposes

### Transfer orchestrators

| Module | Class | Description |
|--------|-------|-------------|
| `transfer.py` | `ModeATransfer` | Core 7-step activation transfer pipeline |
| `mode_aq.py` | `ModeAQTransfer` | Quantisation-aware variant (extends Mode A) |
| `mode_w.py` | `ModeWTransfer` | Weight-level transfer |
| `mode_b.py` | `ModeBTransfer` | Stub (planned) |
| `mode_c.py` | `ModeCTransfer` | Stub (planned) |
| `mode_d.py` | `ModeDTransfer` | Stub (planned) |
| `swap.py` | `SWAPProjection` | Bidirectional transfer |

### Hub space

| Module | Classes | Description |
|--------|---------|-------------|
| `uhs.py` | `UniversalHubSpace`, `EncoderMLP`, `DecoderMLP` | Shared 2048-dim latent space with encoder/decoder pairs |

### Measurement

| Module | Classes | Description |
|--------|---------|-------------|
| `fingerprint.py` | `ActivationFingerprint`, `LayerFingerprint` | Hook-based activation statistics |
| `drift.py` | `DriftMeasure`, `WeightDriftMeasure` | KL-divergence and weight-space fidelity |
| `correspondence.py` | `LayerCorrespondence`, `linear_cka` | Cross-model layer alignment via CKA |

### Token system

| Module | Classes | Description |
|--------|---------|-------------|
| `token.py` | `TesseraToken`, `KnowledgeType`, `TokenSerializer` | Token dataclass and legacy serialisation |
| `binary.py` | `TBFSerializer`, `QuantType` | TBF v1.1 compact binary format |

### Swarm and governance

| Module | Classes | Description |
|--------|---------|-------------|
| `swarm.py` | `SwarmAggregator`, `AggregationStrategy` | Multi-token aggregation |
| `policy.py` | `RoundPolicy`, `accept_token` | Acceptance rules and governance |
| `credits.py` | `CreditsLedger`, `CreditEntry` | Utility scoring and credit tracking |

### Security and compliance

| Module | Functions | Description |
|--------|-----------|-------------|
| `signing.py` | `sign_token`, `verify_token_signature`, etc. | Ed25519 token authentication |
| `privacy.py` | `DifferentialPrivacy` | Gaussian (ε, δ)-DP mechanism |
| `audit.py` | `AuditLog`, `AuditEntry` | Immutable logging, AI-BOM, compliance packaging |

### Infrastructure

| Module | Classes | Description |
|--------|---------|-------------|
| `gates.py` | `ProjectionType`, `ProjectionHint` | Orthogonal, conditional, scaling, reshape projections |
| `weight_ops.py` | `WeightSnapshot`, `WeightStats` | Weight extraction, SVD compression |
| `registry.py` | `AnchorRegistry` | Local file-based model registry |

### Interfaces

| Module | Description |
|--------|-------------|
| `api.py` | REST API server |
| `cli.py` | Command-line interface |
| `mcp_server.py` | Model Context Protocol server |

---

## Next steps

- [[API Reference]] — all 77 public exports
- [[How It Works]] — the transfer pipeline in detail
