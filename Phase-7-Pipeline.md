# Phase 7 — Task Parallelism (Pipeline)

**File:** `src/pipeline.py`  
**Parallelism:** Task parallel — producer-consumer pipeline  
**Key idea:** Different tasks (verify vs log) running concurrently in separate threads

---

## Architecture

```
python src/pipeline.py --mode skip-chain   # or with-chain

Thread 1 (Verifier — Stage A):  [verify op1][verify op2]...[verify opN] → done
Thread 2 (Logger   — Stage B):              [log batch1]       [log batch2]...

Producer → Queue → Consumer
```

**This is task parallelism** — not data parallelism. The two threads do *different* jobs, not the same job on different data.

**Why this design?**  
- Verification: CPU-bound (0.3s for 500 ops) — fast, should not block on blockchain
- Blockchain logging: I/O-bound (12s per batch) — slow, serialised by nonce
- Decoupling them via a queue allows verification to run continuously while logging happens in background

---

## Skip-chain Result (mock logger, no blockchain)

![Pipeline Skip-chain](images/phase7_pipeline_skip.png)

```
mode: skip-chain | workload: 50,000 ops

pipeline time  : 31.429s
T_sequential   : 32.465s
speedup S(2)   : 1.03x
efficiency E(2): 51.6%
```

**Why only 1.03x?**  
In skip-chain mode, the mock logger is *instant* (no sleep). The verifier is the sole bottleneck (~31s). The pipeline architecture is correct — but when one stage is instant, there's no overlap to exploit. Speedup comes only from eliminating thread setup overhead.

---

## With-chain Result (real Ethereum Sepolia TX)

![Pipeline with-chain part 1](images/phase7_pipeline_withchain_1.png)
![Pipeline with-chain result](images/phase7_pipeline_withchain_2.png)

```
mode: with-chain | workload: 500 ops | 10 TX batches

pipeline time  : 124.319s
T_sequential   : 127.301s   (sequential_with_chain baseline)
speedup S(2)   : 1.02x
```

**Why only 1.02x with real blockchain?**  
Single wallet → Ethereum nonce must increase monotonically → TX batches confirm *one at a time* → no I/O overlap despite two threads. Thread coordination overhead nearly cancels the minimal gain.

**Key lesson:** Task parallelism only helps when *both tasks can genuinely run simultaneously*. With one wallet, the logger is effectively sequential regardless of threads.

**Solution:** MPI with separate wallets per rank (Phase 8) → genuine parallel TX submission → 2.12x speedup.

---

## Sentinel pattern (correct pipeline termination)

```python
# Verifier signals completion
result_queue.put(SENTINEL)   # SENTINEL = None

# Logger exits cleanly
while True:
    batch = result_queue.get()
    if batch is SENTINEL:
        break
    log_batch(batch)
```

The sentinel ensures the logger processes all batches before exiting — no TX hashes are lost.

---

## Run commands

```bash
# Skip-chain (CPU pipeline only)
python3 src/pipeline.py --workload data/workload.json --mode skip-chain

# With-chain (real Sepolia TX)
python3 src/pipeline.py --workload data/workload_small.json --mode with-chain
```
