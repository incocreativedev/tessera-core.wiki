Tessera uses Ed25519 digital signatures to authenticate tokens — proving who created a token and that it hasn't been tampered with since creation.

---

## Why sign tokens?

In a swarm setting, multiple contributors submit tokens to a shared aggregation round. Without signatures, there's no way to verify that a token actually came from the claimed contributor, or that it wasn't modified in transit.

Signing solves both problems: the signature proves authorship (only the holder of the private key could have created it) and integrity (any modification invalidates the signature).

---

## Generating keys

```python
from tessera import generate_keypair, save_private_key

# Generate once, store securely
private_key, public_key = generate_keypair()

# Save to disk (PEM format)
save_private_key(private_key, "my_key.pem")
```

The private key is an Ed25519 private key. Keep it secret. The public key can be shared freely — it's used by others to verify your signatures.

---

## Signing a token

```python
from tessera import sign_token

# Signs in-place — modifies token.custom_metadata
sign_token(token, private_key)
```

This adds three fields to `token.custom_metadata`:

| Field | Value |
|-------|-------|
| `signature_hex` | The Ed25519 signature as a hex string |
| `public_key_hex` | Your public key as a hex string |
| `signed_fields` | List of fields covered by the signature |

The signature covers six canonical fields: `contributor_id`, `swarm_round_id`, `local_data_fingerprint`, `uhs_vector_sha256`, `timestamp`, and `knowledge_type`. These are serialised to canonical JSON before signing.

---

## Verifying a signature

```python
from tessera import verify_token_signature

# Basic verification (checks signature is valid)
is_valid, message = verify_token_signature(token)

# Verify against a specific public key (checks authorship)
is_valid, message = verify_token_signature(token, expected_public_key=their_public_key)
```

`is_valid` is `True` if the signature is mathematically valid (and matches the expected key, if provided). `message` gives a human-readable explanation of the result.

---

## Checking if a token is signed

```python
from tessera import is_signed

if is_signed(token):
    print("Token has a signature")
```

---

## Stripping signatures

```python
from tessera import strip_signature

# Returns a copy with signature fields removed
clean_token = strip_signature(token)
```

Useful when you need to re-sign a token or remove authentication before sharing publicly.

---

## Key serialisation

```python
from tessera import (
    save_private_key, load_private_key,
    private_key_to_pem, private_key_from_pem,
    public_key_to_hex, public_key_from_hex,
)

# File-based
save_private_key(private_key, "key.pem")
loaded_key = load_private_key("key.pem")

# In-memory (PEM bytes)
pem_bytes = private_key_to_pem(private_key)
key = private_key_from_pem(pem_bytes)

# Public key as hex (for sharing, embedding in configs)
hex_str = public_key_to_hex(public_key)
pub = public_key_from_hex(hex_str)
```

---

## Swarm integration

The swarm validator can require signatures:

```python
from tessera import validate_for_swarm

# Rejects tokens without valid signatures
validate_for_swarm(token, require_signature=True)
```

When `require_signature=True`, the validator imports `verify_token_signature` and rejects any token that is unsigned or has an invalid signature.

---

## Audit integration

When a signed token is submitted to an audit log, the audit entry automatically records:

- `signed` — whether the token was signed
- `signature_valid` — whether the signature verified successfully
- `public_key_hex` — the signer's public key

This creates an immutable record linking tokens to their authenticated creators.

---

## Next steps

- [[Swarm Rounds]] — where signed tokens get aggregated
- [[Audit Trail]] — compliance logging with signature records
- [[Differential Privacy]] — privacy guarantees on top of authentication
