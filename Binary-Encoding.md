TBF (Tessera Binary Format) v1.1 is the compact wire format for Tessera tokens. This page documents the byte-level layout for implementors building parsers or interop tools.

---

## Header (12 bytes)

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| 0 | 4 | Magic | `0x54425346` (`TBSF` in ASCII) |
| 4 | 2 | Version | `0x0101` (v1.1) |
| 6 | 2 | Flags | Bit flags (see below) |
| 8 | 4 | Metadata length | Length of MessagePack metadata in bytes |

### Flags

| Bit | Meaning |
|-----|---------|
| 0 | HMAC trailer present |
| 1 | Vector payload is quantised |
| 2–15 | Reserved (must be 0) |

---

## Metadata section

Immediately follows the header. Encoded as MessagePack (compact binary JSON-like format). Contains all token fields except the UHS vector itself: contributor_id, knowledge_type, drift_score, privacy parameters, timestamp, custom_metadata, and lineage.

---

## Alignment padding

After the metadata section, zero-bytes are inserted to align the next section to a 64-byte boundary. This alignment allows memory-mapped access to the vector payload without copying.

---

## Vector payload

The UHS vector, quantised according to the `QuantType` specified at save time. The payload length depends on the hub dimension and quantisation:

| QuantType | Bytes per element | Payload size (2048-dim) |
|-----------|-------------------|------------------------|
| FLOAT32 | 4 | 8,192 |
| FLOAT16 | 2 | 4,096 |
| BFLOAT16 | 2 | 4,096 |
| INT8 | 1 + scale/zp overhead | ~2,056 |

For INT8, affine quantisation parameters (scale and zero_point) are stored as a small prefix before the quantised values.

---

## CRC-32C (4 bytes)

CRC-32C checksum over the entire file from magic bytes through the end of the vector payload. Verified on load to detect corruption.

---

## HMAC-SHA256 trailer (32 bytes, optional)

Present only when flag bit 0 is set. HMAC-SHA256 computed over the entire file (header + metadata + padding + payload + CRC) using a shared secret key. Provides authentication — proves the file was created by someone who knows the key.

---

## Parsing pseudocode

```
read magic (4 bytes) → verify == 0x54425346
read version (2 bytes) → verify == 0x0101
read flags (2 bytes)
read metadata_len (4 bytes)
read metadata (metadata_len bytes) → msgpack.unpack()
skip padding to next 64-byte boundary
read vector payload (remaining - 4 - (32 if HMAC flag))
read crc32c (4 bytes) → verify against computed CRC
if HMAC flag:
    read hmac (32 bytes) → verify with key
```

---

## Next steps

- [[Token Formats]] — high-level format comparison
- [[Getting Started]] — using TBFSerializer in code
