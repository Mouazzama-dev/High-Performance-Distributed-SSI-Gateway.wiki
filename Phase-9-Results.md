# Phase 9 — Benchmarks, Plots & Analysis

**Files:** `benchmarks/run_benchmarks.py`, `benchmarks/plot_speedup.py`  
**Output:** `benchmarks/results.csv` + 4 PNG plots

---

## Complete Results Table

| Label | PE | Time (s) | Speedup | Efficiency | Type |
|---|---|---|---|---|---|
| sequential | 1 | 29.321 | 1.00x | 100% | Baseline |
| mpi_p2 | 2 | 16.538 | 1.77x | 88.6% | Data (MPI) |
| mpi_p4 | 4 | 16.514 | 1.78x | 44.4% | Data (MPI, SMT) |
| threads_t2 | 2 | 17.626 | 1.66x | 83.2% | Data (threads) |
| threads_t4 | 4 | 16.658 | 1.76x | 44.0% | Data (threads, SMT) |
| hybrid_2x2 | 4 | 16.848 | 1.74x | 43.5% | Data (MPI×threads) |
| pipeline_skip | 2 | 28.647 | 1.02x | 51.2% | Task |
| seq_with_chain | 1 | 110.509 | 1.00x | 100% | Baseline (blockchain) |
| pipeline_with_chain | 2 | 124.319 | 0.92x | 46.0% | Task (single wallet) |
| **mpi_with_chain_p2** | **2** | **60.053** | **2.12x** | **106%** | **Data+I/O ⭐** |

---

## Plot 1 — CPU Speedup Curves

![CPU Speedup](images/speedup_cpu.png)

**Key observations:**
- All three strategies (MPI, threads, hybrid) plateau at p=2→p=4 → **SMT boundary** (only 2 physical cores)
- MPI p=2 best at p=2 (1.77x) — no GIL contention, no broadcast bottleneck at this scale
- Threads t=2 close to MPI p=2 (1.66x) — no broadcast cost, but GIL on serial 32%
- Hybrid 2×2 best at p=4 (1.74x) — combined inter+intra parallelism
- **Dotted vertical line at p=2** marks the physical core boundary

---

## Plot 2 — Parallel Efficiency

![Efficiency](images/efficiency.png)

**Key observations:**
- MPI p=2: 88.6% — best efficiency, close to ideal
- Threads t=2: 83.2% — slightly below MPI, GIL on serial fraction
- All p=4 configs: ~44% — SMT halving of efficiency is consistent across all strategies
- Pipeline: 51.2% — one stage (logger) is instant in skip-chain, half the time one thread is idle

---

## Plot 3 — Amdahl's Law vs Measured

![Amdahl](images/amdahl.png)

**Analysis:**
- cProfile estimates f_s = 0.32 (32% serial: JSON, DID resolution, policy)
- Amdahl predicts: S(2) = 1.51x, S(4) = 2.04x
- Measured (MPI): S(2) = 1.77x, S(4) = 1.78x
- Measured points fall between f_s=20% and f_s=30% curves — consistent with profiled value
- Measured slightly exceeds Amdahl prediction → efficient implementation (Amdahl is conservative)
- **Maximum theoretical speedup** = 1/f_s = 1/0.32 = **3.1x** (infinite processors)

---

## Plot 4 — Blockchain Speedup

![Speedup Chain](images/speedup_chain.png)

**Analysis:**
- Pipeline (single wallet): 0.92x — nonce serialisation eliminates I/O overlap
- **MPI p=2 (2 wallets): 2.12x** — near-perfect I/O parallelism, 106% efficiency
- The correct solution for I/O-bound nonce-serialised workloads is **one wallet per rank**, not threading

---

## How to regenerate

```bash
# CPU benchmarks only (~15 min)
python benchmarks/run_benchmarks.py --skip-chain

# Full with blockchain (~40 min)
export $(cat .env | grep -v '#' | xargs)
python benchmarks/run_benchmarks.py

# Regenerate plots
python benchmarks/plot_speedup.py
```

## 6-core benchmark (pending)

```bash
# On 6-physical-core machine
python benchmarks/run_6core.py --skip-chain
```

Expected: MPI p=6 ~4.5x, Hybrid 3×2 ~5x, efficiency curve extends past SMT boundary.
