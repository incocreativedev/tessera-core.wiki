# Tessera — AI-to-AI Knowledge Transfer

**Tessera** is an open protocol that lets trained neural networks transfer what they've learned to untrained models across completely different architectures. It encodes knowledge as activation-level representations, routes transfers through a Universal Hub Space, and verifies fidelity with formal drift metrics.

Think of it as the missing "knowledge layer" in the AI stack — MCP connects models to tools, A2A coordinates agents, and Tessera lets them teach each other.

---

## At a glance

| | |
|---|---|
| **Current version** | 0.1.0 |
| **Python** | 3.9+ |
| **PyTorch** | 2.0+ |
| **Licence** | Apache 2.0 |
| **Tests** | 389 passing |
| **Public exports** | 77 |

---

## Core idea

Traditional knowledge distillation transfers *what* a model predicts (logits). Tessera transfers *how* a model thinks (activation patterns). This makes it architecture-agnostic — a Transformer can teach an LSTM, a CNN can teach an MLP, and a 7B parameter model can teach a quantised INT8 edge model.

Every model needs just **one** encoder and **one** decoder calibrated against a shared 2048-dimensional hub space. Adding a new architecture costs O(1), not O(N) pairwise mappings.

---

## What's in the box

| Layer | Modules | Purpose |
|-------|---------|---------|
| **Transfer** | `transfer.py`, `mode_aq.py`, `mode_w.py`, `mode_b.py`, `mode_c.py`, `mode_d.py`, `swap.py` | Knowledge transfer orchestrators (Mode A, AQ, W, B, C, D, SWAP) |
| **Hub Space** | `uhs.py` | Universal Hub Space — shared 2048-dim latent space with encoder/decoder MLPs |
| **Measurement** | `fingerprint.py`, `drift.py`, `correspondence.py` | Activation statistics, KL-divergence drift, layer correspondence (CKA) |
| **Tokens** | `token.py`, `binary.py` | Self-describing TesseraToken, TBF v1.1 compact binary format |
| **Swarm** | `swarm.py`, `policy.py`, `credits.py` | Multi-contributor aggregation, acceptance policy, utility-based credits |
| **Security** | `signing.py`, `privacy.py` | Ed25519 token signing, Gaussian differential privacy |
| **Audit** | `audit.py` | Immutable audit trail, AI-BOM generation, compliance packaging |
| **Infrastructure** | `gates.py`, `weight_ops.py`, `registry.py` | Projection types, weight operations, local anchor registry |
| **Interfaces** | `api.py`, `cli.py`, `mcp_server.py` | REST API, command-line interface, MCP server |

---

## Quick start

```bash
pip install tessera-core
```

```python
from tessera import ModeATransfer

transfer = ModeATransfer(
    transmitter=trained_model,
    receiver=untrained_model,
    transmitter_id="model_a",
    receiver_id="model_b",
)

token = transfer.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
    privacy_epsilon=1.0,
)
```

See [[Getting Started]] for the full walkthrough.

---

## Wiki contents

### Fundamentals
- [[Getting Started]] — Installation, first transfer, saving/loading tokens
- [[How It Works]] — The 7-step pipeline explained
- [[Universal Hub Space]] — Encoder/decoder architecture and training

### Transfer modes
- [[Mode A — Activation Transfer]] — The core transfer pipeline
- [[Mode AQ — Quantisation-Aware Transfer]] — INT8/INT4/FP16 edge deployment
- [[Mode W — Weight Transfer]] — Direct weight-space transfer
- [[SWAP — Bidirectional Transfer]] — Two-way knowledge exchange

### Swarm & governance
- [[Swarm Rounds]] — Multi-contributor aggregation
- [[Policy & Acceptance]] — Round governance and contributor rules
- [[Credits & Utility]] — Quality/novelty/freshness scoring

### Security & compliance
- [[Token Signing]] — Ed25519 authentication
- [[Differential Privacy]] — Gaussian mechanism and (ε, δ) budgets
- [[Audit Trail]] — Immutable logging and compliance packaging

### Serialisation
- [[Token Formats]] — SafeTensors (legacy) vs TBF v1.1
- [[Binary Encoding]] — TBF wire format, quantisation, HMAC

### Reference
- [[Architecture Map]] — Module dependency graph
- [[API Reference]] — All 77 public exports
- [[Troubleshooting]] — Common issues and fixes
- [[Cross-Architecture Benchmarks]] — Validation results across Transformer, MLP, Conv, LSTM

---

Built by [Inco Creative](https://incocreative.com) · [GitHub](https://github.com/incocreativedev/tessera-core) · Apache 2.0
