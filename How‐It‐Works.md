# How It Works

Tessera transfers *how a model behaves* (activation patterns), not *what it stores* (weights). This is what makes it architecture-agnostic — a Transformer can teach a CNN, because both can be described by what their internal layers do when processing data.

---

## The 7-step pipeline (Mode A)

Mode A is the core transfer mode. Every other mode builds on or modifies this pipeline.

### Step 1 — Fingerprint

Hook into both models and collect per-layer activation statistics (mean, variance, PCA components, intrinsic dimensionality) over the training data. This tells Tessera what each model's internal representations look like.

```
transmitter layers → activation stats → fingerprint
receiver layers    → activation stats → fingerprint
```

### Step 2 — Compatibility check

Compute cosine similarity between middle-layer activation centroids. This gives an early signal for how hard the transfer will be. Negative compatibility isn't fatal, but it means the UHS has to work harder.

### Step 3 — Train transmitter UHS

Train an encoder/decoder MLP pair that maps the transmitter's activation space into the 2048-dimensional Universal Hub Space and back. Training uses InfoNCE (contrastive) loss plus reconstruction loss.

```
transmitter activations → EncoderMLP → hub vector (2048-dim) → DecoderMLP → reconstructed activations
```

### Step 4 — Train receiver UHS

Same as step 3, but for the receiver. Now both models have learned projections into the same shared space.

### Step 5 — Encode and decode

Project transmitter activations into the hub space, then decode them into the receiver's representation space. These decoded activations become the **transfer targets**.

```
TX activations → TX encoder → hub → RX decoder → target activations
```

### Step 6 — Fine-tune receiver

Train the receiver so its actual activations align with the decoded targets. This uses MSE loss on middle-layer activations with a small learning rate to avoid catastrophic forgetting.

### Step 7 — Measure and package

Compute KL-divergence between the transmitter's and receiver's activation distributions (drift score). Package everything into a self-describing TesseraToken with metadata, the UHS vector, privacy guarantees, and lineage.

---

## Why activations, not weights?

Weights are architecture-specific — a Transformer's attention matrices are meaningless to a CNN. But activations describe *what happens* when data flows through a model, and that behavioural description can be mapped across any architecture through the Universal Hub Space.

This is why Tessera scales as O(N) rather than O(N²). Each new architecture needs one encoder and one decoder against the hub. Every existing architecture can immediately send to or receive from it.

---

## Key metrics to watch

| Metric | Good | Warning | What it means |
|--------|------|---------|---------------|
| UHS round-trip error | < 0.3 | > 0.5 | How faithfully the hub represents each model's activations |
| Drift score | < 10 | > 100 | KL divergence between TX and RX activation distributions after transfer |
| Compatibility score | > 0.5 | < 0 | Cosine similarity of middle-layer centroids (pre-transfer) |
| Accuracy delta | Positive | Negative | Change in receiver task performance after transfer |

---

## Next steps

- [[Universal Hub Space]] — deeper dive into the encoder/decoder architecture
- [[Mode A — Activation Transfer]] — full API reference for the core pipeline
- [[Mode AQ — Quantisation-Aware Transfer]] — the quantisation-aware variant for edge deployment
