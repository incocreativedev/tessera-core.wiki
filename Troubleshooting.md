Common issues and how to fix them, in priority order.

---

## High drift score (>100)

**What it means:** KL divergence between transmitter and receiver activation distributions is large. The receiver hasn't aligned with the transmitter's knowledge.

**Likely causes:**
- The transmitter wasn't well-trained on the reference data
- The architecture gap is too large for the current UHS capacity

**Fixes:**
- Train the transmitter to convergence before running the transfer
- Increase `uhs_epochs` (try 15–20)
- Increase `hub_dim` (try 4096 for models wider than 512)
- Try a smaller architectural gap to validate the pipeline first

---

## High UHS round-trip error (>0.5)

**What it means:** The encoder/decoder pair can't faithfully reconstruct activations through the hub space. Information is being lost in the projection.

**Likely causes:**
- Insufficient UHS training epochs
- The model's activation space is higher-dimensional than the hub can represent

**Fixes:**
- Increase UHS training epochs (try 15–20)
- Increase `hub_dim` — default is 2048, try 4096 for models with d_model > 512, or 8192 for d_model > 2048

---

## Receiver accuracy drops after transfer

**What it means:** The fine-tuning step is overwriting useful features the receiver already had (catastrophic forgetting).

**Likely causes:**
- Fine-tuning learning rate too high
- Too many fine-tuning epochs
- Receiver had pre-trained features worth preserving

**Fixes:**
- Reduce `finetune_epochs`
- Reduce `finetune_lr`
- Freeze earlier layers of the receiver before transfer

---

## Negative compatibility score

**What it means:** Cosine similarity between middle-layer activation centroids is negative. The two models have learned opposing representational structures.

**Is this fatal?** Not necessarily. The UHS can bridge representational gaps. But it means the transfer has to work harder.

**Fixes:**
- Ensure both models are processing the same data distribution
- Increase UHS training epochs
- Check that both models are using the same tokeniser/preprocessing

---

## Low SQNR in Mode AQ (<10 dB)

**What it means:** The quantisation-aware transfer is losing too much information during fake quantisation.

**Likely causes:**
- Target precision too aggressive (INT4 for a complex task)
- Activations have very large dynamic range
- Insufficient calibration batches

**Fixes:**
- Try INT8 before INT4
- Increase `calibration_batches` in `QuantConfig`
- Enable per-channel quantisation (`per_channel=True`) for better precision
- Check clipping fraction — if >5%, the scale factor needs adjustment

---

## Signature verification fails

**What it means:** `verify_token_signature()` returns `(False, ...)`.

**Likely causes:**
- Token was modified after signing (any field change invalidates the signature)
- Wrong public key used for verification
- Token was stripped and re-signed with a different key

**Fixes:**
- Re-sign the token with `sign_token()` after any modifications
- Verify the public key matches the expected contributor
- Check `token.custom_metadata["signed_fields"]` to see what's covered by the signature

---

## TBF file fails CRC check

**What it means:** The file was corrupted in transit or storage.

**Fixes:**
- Re-download or re-transfer the file
- If using HMAC, verify the HMAC key matches

---

## Import errors

If `from tessera import ModeAQTransfer` fails, ensure you have the latest version:

```bash
pip install --upgrade tessera-core
```

Mode AQ, signing, and the audit module were added after the initial 0.1.0 release.

---

## Next steps

- [[Getting Started]] — verify your setup
- [[Cross-Architecture Benchmarks]] — expected performance baselines
