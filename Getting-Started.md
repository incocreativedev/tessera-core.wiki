# Getting Started

## Installation

**From PyPI** (recommended):

```bash
pip install tessera-core
```

**From source** (for development):

```bash
git clone https://github.com/incocreativedev/tessera-core.git
cd tessera-core
pip install -e ".[dev]"
```

**Requirements:** Python 3.9+, PyTorch 2.0+, NumPy 1.21+, SciPy 1.8+, safetensors 0.3+, msgpack 1.0+, cryptography 41.0+.

---

## Your first transfer

The simplest possible Tessera transfer takes a trained model and an untrained model, and makes the untrained model behave more like the trained one — without sharing weights.

```python
import torch
from tessera import ModeATransfer

# Suppose you have:
#   trained_model  — a model that has learned your task
#   untrained_model — a different architecture, randomly initialised
#   train_loader   — DataLoader with your training data
#   val_loader     — DataLoader with your validation data

transfer = ModeATransfer(
    transmitter=trained_model,
    receiver=untrained_model,
    transmitter_id="teacher_v1",
    receiver_id="student_v1",
)

token = transfer.execute(
    train_dataloader=train_loader,
    val_dataloader=val_loader,
    privacy_epsilon=1.0,  # differential privacy budget
)

print(f"Transfer complete. Drift: {token.drift_score:.2f}")
```

That's it. The `token` object contains everything that happened during the transfer — metadata, the UHS vector, drift scores, privacy budget, and lineage information.

---

## Saving and loading tokens

### TBF format (recommended)

TBF (Tessera Binary Format) v1.1 is a single-file compact format with built-in integrity checks.

```python
from tessera import TBFSerializer, QuantType

# Save with FLOAT16 quantisation (standard production use)
TBFSerializer.save("my_transfer.tbf", token, quant=QuantType.FLOAT16)

# Load it back
loaded_token = TBFSerializer.load("my_transfer.tbf")
```

Available quantisation levels for TBF:

| QuantType | Bits | Size (2048-dim) | Use case |
|-----------|------|-----------------|----------|
| `FLOAT32` | 32 | ~8.7 KB | Lossless, debugging |
| `FLOAT16` | 16 | ~4.6 KB | Standard production |
| `BFLOAT16` | 16 | ~4.6 KB | Training-friendly |
| `INT8` | 8 | ~2.5 KB | Bandwidth-constrained |

### Legacy format (SafeTensors + JSON)

```python
from tessera import TokenSerializer

# Save (creates two files: .safetensors + .json)
TokenSerializer.save_token(token, "my_transfer.safetensors")

# Load
loaded_token = TokenSerializer.load_token("my_transfer.safetensors")
```

Use this when you need human-readable metadata for debugging.

---

## Signing tokens

Every token can be cryptographically signed with Ed25519 to prove who created it.

```python
from tessera import generate_keypair, sign_token, verify_token_signature

# Generate a keypair (do this once, store the private key securely)
private_key, public_key = generate_keypair()

# Sign the token (modifies token.custom_metadata in-place)
sign_token(token, private_key)

# Verify
is_valid, message = verify_token_signature(token)
print(f"Valid: {is_valid}, Message: {message}")
```

See [[Token Signing]] for full details on key management, serialisation, and swarm integration.

---

## Running the demo

```bash
cd examples
python demo_transfer.py
```

This runs an end-to-end transfer between a 4-layer (128-dim) and 6-layer (256-dim) transformer. Completes on CPU in under 60 seconds.

---

## Next steps

- [[How It Works]] — understand the 7-step pipeline
- [[Mode AQ — Quantisation-Aware Transfer]] — for edge/INT8 deployment
- [[Swarm Rounds]] — multi-contributor aggregation
- [[Troubleshooting]] — when things go wrong
