Tessera has been validated across four structurally different architecture families: Transformer, MLP (feedforward with residual connections), Conv1D, and bidirectional LSTM.

---

## Selected results

From the quick benchmark matrix (20 pairs across 5 model configurations, CPU, seed 42):

| Transmitter | Receiver | Acc Delta | Drift | Notes |
|-------------|----------|----------:|------:|-------|
| MLP 128d/4L | Transformer 64d/2L | **+7.3%** | 35.6 | Best result: cross-family, cross-width |
| Conv 64d/2L | Transformer 128d/4L | +6.0% | 3.5 | Cross-family, width expansion |
| Conv 64d/2L | LSTM 64d/2L | +6.0% | 0.0 | Cross-family: Conv→LSTM |
| Transformer 128d/4L | Transformer 64d/2L | +4.7% | 4.1 | Same family, width reduction |
| MLP 128d/4L | Conv 64d/2L | +3.3% | 5.1 | Cross-family: MLP→Conv |
| LSTM 64d/2L | MLP 128d/4L | +0.7% | 0.0 | Cross-family: LSTM→MLP |
| Transformer 128d/4L | MLP 128d/4L | -9.3% | 8364.7 | Negative transfer, very high drift |

---

## Summary (20 pairs)

- **8 positive transfers** (40%)
- **0 failures** (all completed successfully)
- **Average accuracy delta:** -0.5%
- **4 architecture families** validated with cross-family transfer in every direction

---

## Key findings

**What predicts success:**
- Well-trained transmitter (high TX accuracy)
- Low UHS round-trip error (<0.3) for both models
- Low-to-moderate drift score (<100)

**What predicts failure:**
- Very high drift (>1000) reliably predicts negative outcomes
- Undertrained transmitter (nothing useful to transfer)

**Cross-architecture transfer is viable.** The best results cross both architecture family and hidden dimension. But it's not guaranteed — the combination of transmitter quality, UHS fidelity, and architectural compatibility all matter.

---

## Running the benchmarks

```bash
# Full matrix (27 configurations, ~15 minutes on CPU)
python benchmarks/cross_arch_benchmark.py

# Quick smoke test (4 configurations, ~1 minute)
python benchmarks/cross_arch_benchmark.py --quick
```

Results are written to `benchmarks/results/` as JSON and an HTML dashboard.

---

## Test suite

The repository includes 389 passing tests covering all modules:

```bash
pytest                        # run all tests
pytest -x                     # stop on first failure
pytest tests/test_transfer.py # Mode A tests only
pytest tests/test_mode_aq.py  # Mode AQ tests only
pytest tests/test_signing.py  # signing tests only
```

---

## Next steps

- [[Troubleshooting]] — when transfer quality is poor
- [[How It Works]] — understanding the pipeline
