# Phase 3 — Sequential Baseline

**File:** `src/sequential.py`  
**Purpose:** Honest T_sequential measurement — all speedup calculations use this number.

---

## What it does

Plain sequential loop — no parallelism, no tricks. Processes all 50,000 operations one by one:

```python
for op in ops:
    result = verify_operation(op, registry, root_did)
    counts[result] += 1
```

**Critical:** This baseline must be measured correctly. A wrong baseline poisons every speedup number. We run it multiple times and use the average.

---

## cProfile Run (Phase 2+3 combined)

cProfile confirms **which function is the bottleneck** — justifying our choice to parallelize verification.

![cProfile + Sequential](images/phase2_cprofile_sequential.png)

**Key findings from cProfile (100-op sample):**

| Function | Calls | Time | % Total |
|---|---|---|---|
| `Ed25519PublicKey.verify` (C ext) | 292 | 0.079s | **61.7%** |
| `_verify_signed_doc` | 292 | 0.099s | 77.3% cumulative |
| `resolve_did_key` | 292 | 0.026s | 20.3% |
| `json.dumps` (canonical) | 292 | 0.013s | 10.2% |

**292 calls for 100 operations** = 2.92 Ed25519 verifications per op on average (3-level chain, some invalid ops exit early).

**68% of time is in the Ed25519 C extension** — CPU-bound, GIL-free → perfect target for parallelisation.

---

## Full Sequential Run

![Sequential Full Run](images/phase3_sequential_run.png)

**Results:**
```
total ops    : 50,000
wall time    : 33.198s
throughput   : 1,506 ops/sec
per-op       : 0.66 ms

VALID          : 46,022  (92.0%)
INVALID_CRYPTO : 1,978   (4.0%)   ← tampered VP caught by crypto
INVALID_POLICY : 2,000   (4.0%)   ← unauthorized action

T_sequential = 33.198s
```

**Note:** T_sequential varies slightly between runs (32.2s–33.5s) due to OS scheduling. The benchmark harness uses the value measured in each fresh run as the baseline for that run's speedup calculation.

---

## Run command

```bash
# With cProfile
python3 src/sequential.py --workload data/workload.json --profile

# Full baseline
python3 src/sequential.py --workload data/workload.json
```
