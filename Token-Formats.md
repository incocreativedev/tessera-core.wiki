Tessera tokens can be serialised in two formats: the legacy SafeTensors + JSON pair, or the compact TBF v1.1 binary format.

---

## TBF v1.1 (recommended)

TBF (Tessera Binary Format) is a single-file format optimised for production use. It stores metadata as MessagePack, the UHS vector as a 64-byte-aligned binary payload, and an optional HMAC-SHA256 trailer for authentication.

```python
from tessera import TBFSerializer, QuantType

# Save
TBFSerializer.save("transfer.tbf", token, quant=QuantType.FLOAT16)

# Load
loaded = TBFSerializer.load("transfer.tbf")

# Save with HMAC authentication
TBFSerializer.save("transfer.tbf", token, quant=QuantType.FLOAT16, hmac_key=b"secret")

# Load with HMAC verification
loaded = TBFSerializer.load("transfer.tbf", hmac_key=b"secret")
```

### Quantisation levels

| QuantType | Bits | Size (2048-dim) | Precision loss | Use case |
|-----------|------|-----------------|----------------|----------|
| `FLOAT32` | 32 | ~8.7 KB | None | Lossless debugging |
| `FLOAT16` | 16 | ~4.6 KB | Negligible | Standard production |
| `BFLOAT16` | 16 | ~4.6 KB | Negligible | Training-compatible |
| `INT8` | 8 | ~2.5 KB | Minimal | Bandwidth-constrained |

### File structure

```
┌──────────────────────────────────┐
│ Magic bytes (4B)                 │
│ Version (2B)                     │
│ Flags (2B)                       │
│ Metadata length (4B)             │
│ MessagePack metadata (variable)  │
│ Padding to 64-byte alignment     │
│ Vector payload (quantised)       │
│ CRC-32C (4B)                     │
│ HMAC-SHA256 trailer (optional)   │
└──────────────────────────────────┘
```

The CRC-32C provides integrity checking. The optional HMAC-SHA256 trailer provides authentication — proving the file was created by someone who knows the HMAC key.

---

## Legacy format (SafeTensors + JSON)

The legacy format uses two files: a SafeTensors file for the UHS vector and a JSON file for metadata.

```python
from tessera import TokenSerializer

# Save (creates .safetensors + .json)
TokenSerializer.save_token(token, "transfer.safetensors")

# Load
loaded = TokenSerializer.load_token("transfer.safetensors")
```

Use this when you need human-readable metadata for debugging or when interoperating with tools that read SafeTensors natively.

---

## Choosing a format

| | TBF v1.1 | Legacy |
|---|---|---|
| Files | 1 | 2 |
| Size | Smaller (quantised) | Larger (always float32) |
| Integrity | CRC-32C + optional HMAC | None |
| Human-readable metadata | No (MessagePack) | Yes (JSON) |
| Recommended for | Production, swarm, storage | Debugging, inspection |

---

## Next steps

- [[Binary Encoding]] — detailed TBF wire format specification
- [[Getting Started]] — saving your first token
